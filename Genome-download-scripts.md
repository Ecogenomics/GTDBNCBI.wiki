# Genome download scripts

Three scripts replace the old rsync-based genome mirroring (NCBI [retired rsync on 1 June 2026](https://ncbiinsights.ncbi.nlm.nih.gov/2026/03/25/retire-rsync-support-ftp-downloads/)). They live in `/srv/db/ncbi/new_ftp_structure/`.

| Script | Role |
|---|---|
| `wget_data.sh` | Worker: downloads one genome directory over HTTPS, skips unchanged files, flags failures. |
| `sync_ncbi_list.sh` | Runs `wget_data.sh` over a whole `.lst` with live progress and a per-list failure log. |
| `verify_genomes.sh` | Checks downloaded genomes against NCBI's `md5checksums.txt`; flags/deletes incomplete ones. |

## Hard-won gotchas (read before editing)

- **HTTPS, not rsync.** The `ftp_path` column already contains `https://` URLs. rsync is gone.
- **Concurrency is limited by NCBI, not your CPUs.** Use `-j6` (8 max). More connections make NCBI return `503 Service Unavailable` and you get **silently incomplete** genomes. Having 20 cores does not mean `-j20` — the download bottleneck is NCBI's rate limit. Cores help only in verification.
- **`--retry-on-http-error=503,429,500,502` is required.** wget does **not** retry HTTP 503 by default — it skips the file and leaves the genome incomplete. This flag is what makes throttled downloads recover.
- **`wget -N` skips by timestamp, not size.** An interrupted (partial) file gets a fresh mtime, so `-N` treats it as up-to-date and never re-fetches it. Recovery requires **deleting** the bad directory (see `verify_genomes.sh --delete`), not just re-running.
- **No per-genome `chmod`.** A `find genomes -exec chmod` inside the per-URL script walks the entire mirror on every genome and stalls the run. `umask 022` sets correct perms on new files instead.
- **GNU parallel on this host is 20151022.** Use `--ungroup` (grouped output / `--bar` stalls this workload). Do **not** use `--joblog` (it silently runs zero jobs in this build). A `--joblog` file is also single-use — reusing one makes parallel skip everything.
- **Failure/retry lists hold bare URLs only** — no labels — so they can be fed straight back into `sync_ncbi_list.sh`.

## `wget_data.sh`

```bash
#!/bin/bash
# wget_data.sh — download one or more NCBI genome assembly directories over HTTPS.
# ARGUMENTS: <fail_log> <url> [url ...]   (fail_log first, so each list keeps its own)
set -u
umask 022

if [ "$#" -lt 2 ]; then
    echo "usage: $0 <fail_log> <url> [url ...]" >&2
    exit 2
fi

FAIL_LOG=$1; shift
overall_rc=0

for url in "$@"; do
    [ -z "$url" ] && continue
    echo ">>> $url"

    wget -r -np -nH --cut-dirs=1 -P genomes \
         -N -nv -e robots=off \
         --retry-connrefused --retry-on-http-error=503,429,500,502 --tries=20 --waitretry=60 --wait=0.3 --random-wait --timeout=60 --read-timeout=120 \
         -R "index.html*,README.txt" \
         --exclude-directories="*/all_assembly_versions,*/representative,*_assembly_structure" \
         "$url"
    rc=$?

    if [ "$rc" -ne 0 ]; then
        echo "!!! DEAD/FAILED (wget exit $rc): $url" >&2
        printf '%s\t%s\n' "$rc" "$url" >> "$FAIL_LOG"
        overall_rc=1
    fi
done

exit "$overall_rc"
```

## `sync_ncbi_list.sh`

Runs `wget_data.sh` over one list with live progress; returns when the list is done.

```bash
./sync_ncbi_list.sh <path/to/list.lst> [jobs]     # jobs defaults to 6
```

Writes `<base>.fail` (dead/failed URLs) and `<base>.log` (full wget output) in the current directory. Loop over all four lists:

```bash
L=/srv/db/gtdb/metadata/release<release#>/ncbi/taxonomy
for f in ar53_refseq bac120_refseq ar53_genbank bac120_genbank; do
    ./sync_ncbi_list.sh "$L/${f}_r<release#>.lst"
done
```

## `verify_genomes.sh`

Checks every downloaded genome against its own `md5checksums.txt` — the only reliable way to catch genomes left **incomplete** by 503 throttling or an interrupted run (wget's exit code and `-N` cannot). Files intentionally skipped during download (`README.txt` and the `*_assembly_structure` / `all_assembly_versions` / `representative` subtrees) are filtered out so their absence is not a false failure.

```bash
./verify_genomes.sh <path/to/list.lst> [--delete]
```

- Writes `<base>.bad` — bare URLs that failed verification.
- `--delete` removes the directory of each failed genome so a follow-up `sync_ncbi_list.sh` re-downloads it cleanly (required, because `-N` would otherwise skip a partial file).

Full download → verify → refetch loop:

```bash
cd /srv/db/ncbi/new_ftp_structure/
L=/srv/db/gtdb/metadata/release<release#>/ncbi/taxonomy

for f in ar53_refseq bac120_refseq ar53_genbank bac120_genbank; do
    ./sync_ncbi_list.sh "$L/${f}_r<release#>.lst"          # 1. download
    ./verify_genomes.sh "$L/${f}_r<release#>.lst" --delete # 2. verify, delete bad
    ./sync_ncbi_list.sh "${f}_r<release#>.bad"             # 3. refetch failures
    ./verify_genomes.sh "$L/${f}_r<release#>.lst"          # 4. confirm clean (.bad empty)
done
```

> Verification `md5sum`s every file, so it is I/O/CPU-bound locally (no NCBI limit) — this is where extra cores help. For the large `bac120` lists, split the list and run several `verify_genomes.sh` instances on the subsets in parallel.
