NCBI updates RefSeq/GenBank on odd-numbered months. We aim to update GTDB annually (September: data download; April: GTDB release). Genome assemblies are mirrored from NCBI's FTP site.

### Download latest NCBI taxonomy

Download NCBI taxonomy on the **same day** you sync with NCBI.

1. Create the NCBI taxonomy metadata directory:

```bash
mkdir -p /srv/db/gtdb/metadata/<release#>/ncbi/taxonomy
```

2. Download and extract the latest NCBI taxonomy database:

```bash
cd /srv/db/gtdb/metadata/<release#>/ncbi/taxonomy
wget https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz
mv taxdump.tar.gz taxdump_<date>.tar.gz   # e.g. taxdump_20220718.tar.gz
mkdir taxdump_<date>
tar xvzf taxdump_<date>.tar.gz -C taxdump_<date>
```

### Download the latest RefSeq and GenBank assembly data

1. Download to `/srv/db/gtdb/metadata/<release>/ncbi/taxonomy`:

```bash
wget https://ftp.ncbi.nlm.nih.gov/genomes/refseq/archaea/assembly_summary.txt  -O assembly_summary_archaea_refseq.txt
wget https://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/assembly_summary.txt -O assembly_summary_bacteria_refseq.txt
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/archaea/assembly_summary.txt -O assembly_summary_archaea_genbank.txt
wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/bacteria/assembly_summary.txt -O assembly_summary_bacteria_genbank.txt

cat assembly_summary_archaea_genbank.txt assembly_summary_bacteria_genbank.txt > assembly_summary_genbank.txt
cat assembly_summary_archaea_refseq.txt  assembly_summary_bacteria_refseq.txt  > assembly_summary_refseq.txt
```

2. Do the same for fungal genomes: [[Fungi - Sync with RefSeq/GenBank]]

3. Remove all genomes associated with `large multi-isolate project`:

```bash
grep -v 'large multi-isolate project' assembly_summary_archaea_genbank.txt > assembly_summary_archaea_genbank_nolargeproject.txt
grep -v 'large multi-isolate project' assembly_summary_bacteria_genbank.txt > assembly_summary_bacteria_genbank_nolargeproject.txt
grep -v 'large multi-isolate project' assembly_summary_bacteria_refseq.txt > assembly_summary_bacteria_refseq_nolargeproject.txt
grep -v 'large multi-isolate project' assembly_summary_archaea_refseq.txt > assembly_summary_archaea_refseq_nolargeproject.txt
```

### Download LPSN data   
[[Select Strains]]

### Generate 7-rank NCBI taxonomy

Place NCBI taxonomy information in `/srv/db/gtdb/metadata/<release>/ncbi/taxonomy`. Using the `taxdump.tar.gz`, `assembly_summary_refseq.txt`, and `assembly_summary_genbank.txt` downloaded previously:

1. Run `gtdb_migration_tk parse_ncbi_taxonomy` to create summary files of the NCBI taxonomy:

```bash
export VERSION=<release#>   # e.g. 237
export DATE=<YYYYMMDD>      # e.g. 20260915

mkdir standardised_taxonomy
cd standardised_taxonomy

gtdb_migration_tk parse_ncbi_taxonomy \
       -t  ../taxdump_$DATE/ \
       --rb ../assembly_summary_bacteria_refseq.txt \
       --ra ../assembly_summary_archaea_refseq.txt \
       --gb ../assembly_summary_bacteria_genbank.txt \
       --ga ../assembly_summary_archaea_genbank.txt \
       -p  ncbi_r$VERSION
```

### Update NCBI FTP sync directory

1. Remove deprecated genomes from the FTP directory:

Because we download each genome individually from the assembly summary file, we
don't know which genomes have been suppressed (removed) at NCBI. We compare the previous
GTDB release's `genome_dirs_ftp.tsv` file against the current NCBI assembly summary
files to identify which genomes to remove from the FTP directory **before** downloading.

```bash
gtdb_migration_tk clean_ftp \
    --new_list_genomes assembly_summary_archaea_genbank_nolargeproject.txt assembly_summary_archaea_refseq_nolargeproject.txt assembly_summary_bacteria_genbank_nolargeproject.txt assembly_summary_bacteria_refseq_nolargeproject.txt \
    --ftp_genome_dirs_file /srv/db/gtdb/metadata/<prev_release>/ncbi/genome_dirs_ftp.tsv \
    --report_dir report_clean_ftp/ \
    --taxonomy_file standardised_taxonomy/ncbi_r<release>_standardized.tsv
```

2. Download each NCBI genome over HTTPS:

   > Note: NCBI [retired rsync on 1 June 2026](https://ncbiinsights.ncbi.nlm.nih.gov/2026/03/25/retire-rsync-support-ftp-downloads/)

```bash
cd /srv/db/ncbi/new_ftp_structure
NCBI_DIR=/srv/db/gtdb/metadata/release<release#>/ncbi/taxonomy

gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_archaea_refseq_nolargeproject.txt" -l assembly_summary_archaea_refseq.log
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_archaea_genbank_nolargeproject.txt" -l assembly_summary_archaea_genbank.log
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_bacteria_refseq_nolargeproject.txt" -l assembly_summary_bacteria_refseq.log
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_bacteria_genbank_nolargeproject.txt" -l assembly_summary_bacteria_genbank.log
```

3. Verify integrity and re-fetch any incomplete genomes:

All genomes should sync with no failures reported (see *.fail files). Proper syncing can be double checked using:

```bash
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_archaea_refseq_nolargeproject.txt" --verify-only -l assembly_summary_archaea_refseq-verify.log
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_archaea_genbank_nolargeproject.txt" --verify-only -l assembly_summary_archaea_genbank-verify.log
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_bacteria_refseq_nolargeproject.txt" --verify-only -l assembly_summary_bacteria_refseq-verify.log
gtdb_migration_tk ncbi_sync -s "$NCBI_DIR/assembly_summary_bacteria_genbank_nolargeproject.txt" --verify-only -l assembly_summary_bacteria_genbank-verify.log
```

If there are genome assemblies that are failing, they can be removed using `--delete` and re-synced from NCBI using the *.fail files as input to `ncbi_sync`.

### Copy from NCBI FTP Directory to GTDB Directories

Before copying, list all records in GenBank and RefSeq FTP folders. This command also verifies that the NCBI FTP directory contains all and only the genomes specified in the NCBI assembly summary.
```bash
gtdb_migration_tk list_genomes -n assembly_summary_archaea_genbank_nolargeproject.txt assembly_summary_archaea_refseq_nolargeproject.txt assembly_summary_bacteria_genbank_nolargeproject.txt assembly_summary_bacteria_refseq_nolargeproject.txt -g /srv/db/ncbi/new_ftp_structure/genomes/all -o /srv/db/gtdb/metadata/<release>/ncbi/genome_dirs_ftp.tsv
```

Create the new <release> folder in `/srv/db/gtdb/genomes/ncbi/`:
```bash
mkdir -p /srv/db/gtdb/genomes/ncbi/<release>/refseq/
mkdir -p /srv/db/gtdb/genomes/ncbi/<release>/genbank/
```

Update RefSeq
```bash
gtdb_migration_tk update_refseq --cpus 20 --ftp_refseq_directory /srv/db/ncbi/new_ftp_structure/genomes/all/ --new_refseq_directory /srv/db/gtdb/genomes/ncbi/<release>/refseq/ --ftp_genome_dirs_file /srv/db/gtdb/metadata/<release>/ncbi/genome_dirs_ftp.tsv --old_genome_dirs_file /srv/db/gtdb/genomes/ncbi/<prev_release>/refseq/genome_dirs.tsv --arc_assembly_summary /srv/db/gtdb/metadata/<release>/ncbi/taxonomy/assembly_summary_archaea_refseq.txt --bac_assembly_summary /srv/db/gtdb/metadata/<release>/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt > /srv/db/gtdb/genomes/ncbi/<release>/refseq/update_refseq_from_ftp_files.log

```

***

**Optional Step**: Manually curate conflicting genomes.    
Sometimes (rarely), NCBI versioning of assembly is conflicting(GCF_000026325.1_ASM2632v1,GCF_000026325.1_ASM2632v2). The log has to be updated manually.
To track which assembly is conflicting:
```
grep 'to_curate' report_gcf.log
```
Go to the genome directory, clean it ( remove duplicate assembly report, copy the proper version..etc) and updated the status ( unmodified/modified...) in report_gcf.log

***


List all records in the new RefSeq folder
```
gtdb_migration_tk list_genomes -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq -o /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/genome_dirs.tsv
```
Update GenBank folder
```
gtdb_migration_tk update_genbank    
--ftp_genbank_directory /srv/db/ncbi/new_ftp_structure/genomes/all/    
--new_genbank_directory ~/tmp_dir/test_update_refseq_multithreads/    
--new_ftp_genbank_dirs_file /srv/db/gtdb/metadata/release<current_release#>/ncbi/ftp_genome_dirs.tsv    
--old_genbank_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release<old_release#>/genbank/genome_dirs.tsv    
--arc_assembly_summary /srv/db/gtdb/metadata/release<current_release#>/ncbi/taxonomy/assembly_summary_archaea_genbank.txt    
--bac_assembly_summary /srv/db/gtdb/metadata/release<current_release#>/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt    
--cpus 30    
--new_refseq_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/genome_dirs.tsv
```
List all records in the new Genbank folder:
```
gtdb_migration_tk list_genomes -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/ -o /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/genome_dirs.tsv
```

For the next steps of the update, go to [[Update database metadata]]
  
====================================================================================================================

*_How update_refseq_from_ftp.py works (TO REVIEW):_

* For each domain:
    * List the RefSeq records present in the FTP folder (they have to be qualified as latest)
    * List the RefSeq records present in the previous GTDB folder
    * If a genome is present in the FTP list but not in the old GTDB list:
        * Add the genome folder to the new gtdb folder
    * If the new genome is actually a new version of an existing genome:
        * Replace the old one by this new one
    * If a genome is not present in the FTP:
        * Delete the genome from GTDB
        * Modify the lists having the deleted genomes.
    * If the genomes is present in both FTP and old GTDB:
        * Compare the checksum file of the 2 folder
        * If the checksum of the genomic.fna.gz and/or protein.faa.gz files are different:
            * Copy the FTP folder to the new GTDB folder
            * Unzip all gz file in the new GTDB folder
            * Update the sha sizes in the GTDB
        * If checksum of the genomic.fna.gz and/or protein.faa.gz files are the same:
            * Copy the old GTDB folder to the new GTDB folder
            * Compare the genbank files between the GTDB folder and FTP folder:
            * If there is a change:
                 * Copy the genbank files from FTP that are different from the GTDB folder
                 * Copy the checksum files from FTP
             * Compare the report files between the GTDB folder and FTP folder:
             * If there is a change:
                 * Copy the report files from FTP that are different from the GTDB folder
		