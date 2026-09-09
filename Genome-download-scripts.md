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

Runs `wget_data.sh` over one list with live progress; returns when the list is done. Usage: `./sync_ncbi_list.sh <list.lst> [jobs]` (jobs default 6). Writes `<base>.fail` (dead/failed URLs) and `<base>.log` (full wget output) in the current directory.

```bash
#!/bin/bash
# sync_ncbi_list.sh — download every genome in ONE NCBI .lst via wget_data.sh,
# with live progress and a per-list failure log. Returns only when the list is done.
set -u

WGET_DATA=/srv/db/ncbi/new_ftp_structure/wget_data.sh
LST=${1:-}
JOBS=${2:-6}     # NCBI throttles higher concurrency with HTTP 503; keep 6-8.

if [ -z "$LST" ] || [ ! -r "$LST" ]; then
    echo "usage: $0 <list.lst> [jobs]   (list not found: '$LST')" >&2
    exit 2
fi
if [ ! -x "$WGET_DATA" ]; then
    echo "error: $WGET_DATA not found or not executable" >&2
    exit 2
fi

base=$(basename "$LST"); base=${base%.lst}
FAIL="$PWD/${base}.fail"
RUNLOG="$PWD/${base}.log"
total=$(wc -l < "$LST")

: > "$FAIL"
: > "$RUNLOG"

echo "Syncing ${base}: ${total} genomes, -j${JOBS}"
echo "  fail log: $FAIL"
echo "  run log : $RUNLOG"

# Download in the background so we can print progress.
cat "$LST" | parallel --ungroup -j"$JOBS" --delay 0.5 "$WGET_DATA" "$FAIL" {} > "$RUNLOG" 2>&1 &
pid=$!

while kill -0 "$pid" 2>/dev/null; do
    done=$(grep -c '^>>>' "$RUNLOG" 2>/dev/null); done=${done:-0}
    failed=$(wc -l < "$FAIL" 2>/dev/null); failed=${failed:-0}
    printf '\r  %s / %s done, %s failed    ' "$done" "$total" "$failed"
    sleep 5
done
wait "$pid"

done=$(grep -c '^>>>' "$RUNLOG" 2>/dev/null); done=${done:-0}
failed=$(wc -l < "$FAIL" 2>/dev/null); failed=${failed:-0}
printf '\r  %s / %s done, %s failed    \n' "$done" "$total" "$failed"
echo "Finished ${base}."
[ "$failed" -gt 0 ] && echo "  -> ${failed} dead/failed URLs listed in $FAIL"
exit 0
```

Loop over all four lists:

```bash
L=/srv/db/gtdb/metadata/release<release#>/ncbi/taxonomy
for f in ar53_refseq bac120_refseq ar53_genbank bac120_genbank; do
    ./sync_ncbi_list.sh "$L/${f}_r<release#>.lst"
done
```

## `verify_genomes.sh`

Checks every downloaded genome against its own `md5checksums.txt` — the only reliable way to catch genomes left **incomplete** by 503 throttling or an interrupted run (wget's exit code and `-N` cannot). `md5sum` is local and CPU-bound (no NCBI limit), so this is where extra cores pay off: it fans out with GNU parallel. Files intentionally skipped during download (`README.txt` and the `*_assembly_structure` / `all_assembly_versions` / `representative` subtrees) are filtered out so their absence is not a false failure.

Usage: `./verify_genomes.sh <list.lst> [jobs] [--delete]` (jobs default 8; use your core count). **Run it from `/srv/db/ncbi/new_ftp_structure/`** — it resolves genome dirs relative to `./genomes/`, same as the download scripts. Writes `<base>.bad` (bare URLs that failed); `--delete` removes each failed genome's directory so a follow-up sync re-downloads it cleanly (required, because `-N` would otherwise skip a partial file).

```bash
#!/bin/bash
# verify_genomes.sh — check downloaded NCBI genomes against md5checksums.txt, in parallel.
# Usage: ./verify_genomes.sh <list.lst> [jobs] [--delete]   (run from .../new_ftp_structure/)
set -u
SELF=$(readlink -f "$0")   # absolute path, so parallel workers can re-invoke this script

# ---- worker mode: check ONE genome; print its URL to stdout iff it FAILS ----
if [ "${1:-}" = "--one" ]; then
    delete=$2; url=$3
    d="genomes/${url#https://ftp.ncbi.nlm.nih.gov/genomes/}"; d="${d%/}"
    if [ ! -d "$d" ] || [ ! -f "$d/md5checksums.txt" ]; then
        [ "$delete" = "1" ] && [ -d "$d" ] && rm -rf "$d"
        echo "$url"; exit 0
    fi
    filtered=$(grep -v -E 'README\.txt|_assembly_structure/|/all_assembly_versions/|/representative/' "$d/md5checksums.txt")
    if ( cd "$d" && printf '%s\n' "$filtered" | md5sum -c --quiet --strict ) >/dev/null 2>&1; then
        :                      # ok -> print nothing
    else
        [ "$delete" = "1" ] && rm -rf "$d"
        echo "$url"            # fail -> emit URL
    fi
    exit 0
fi

# ---- main: parse args and fan out ----
LST=${1:-}
[ -z "$LST" ] || [ ! -r "$LST" ] && { echo "usage: $0 <list.lst> [jobs] [--delete]" >&2; exit 2; }
shift
JOBS=8; DELETE=0
for a in "$@"; do
    case "$a" in
        --delete) DELETE=1 ;;
        [0-9]*)   JOBS=$a ;;
    esac
done

base=$(basename "$LST"); base=${base%.lst}
BAD="$PWD/${base}.bad"
total=$(grep -cve '^[[:space:]]*$' "$LST")

note=""; [ "$DELETE" -eq 1 ] && note=" (delete on fail)"
echo "Verifying ${base}: ${total} genomes, -j${JOBS}${note}"
# each worker prints its URL to stdout only on failure -> collect into BAD.
grep -v '^[[:space:]]*$' "$LST" | parallel --ungroup -j"$JOBS" "$SELF" --one "$DELETE" {} > "$BAD"

bad=$(grep -cve '^[[:space:]]*$' "$BAD")
echo "Failed verification: ${bad} / ${total}  ->  $BAD"
[ "$DELETE" -eq 1 ] && [ "$bad" -gt 0 ] && echo "(bad directories deleted; re-run sync on $BAD to refetch)"
[ "$bad" -eq 0 ] && echo "All genomes verified clean."
exit 0
```

Full download → verify → refetch loop:

```bash
cd /srv/db/ncbi/new_ftp_structure/
L=/srv/db/gtdb/metadata/release<release#>/ncbi/taxonomy

for f in ar53_refseq bac120_refseq ar53_genbank bac120_genbank; do
    ./sync_ncbi_list.sh "$L/${f}_r<release#>.lst"             # 1. download        (-j6, NCBI-limited)
    ./verify_genomes.sh "$L/${f}_r<release#>.lst" 20 --delete # 2. verify + delete bad (-j20, CPU-bound)
    ./sync_ncbi_list.sh "${f}_r<release#>.bad"                # 3. refetch failures
    ./verify_genomes.sh "$L/${f}_r<release#>.lst" 20         # 4. confirm clean (.bad empty)
done
```
