We aim to update GTDB annually (September: NCBI data download; April: GTDB release). Genome assemblies are mirrored from NCBI's FTP site.

 > Note: download NCBI and LPSN metadata files on the **same day** you sync with NCBI genomes

# Conventions

- \<**release**\>: release of GTDB being prepared (e.g. release237 or just 237 depending on context)
- \<**prev_release**\>: prior release of GTDB that is being updated (e.g. release 232 or just 232 depending on context)
- \<**date**\>: date in YYYYMMDD format

# Download latest NCBI metadata files

Download the NCBI taxonomy and assembly summary files, and generate standardised 7-rank NCBI taxonomy files for each genome:
```bash
gtdb_migration_tk ncbi_metadata_sync -o /srv/db/gtdb/metadata/<release>/ncbi -r 237 --group PROK

gtdb_migration_tk ncbi_metadata_sync -o /srv/db/gtdb_fungi/metadata/<release>/ncbi -r 237 --group FUNGI
```

# Download LPSN data

1. Pull LPSN data from website:
```bash
gtdb_migration_tk lpsn pull_html -o /srv/db/gtdb/metadata/<release>/lpsn/lpsn_<date>
```

It may be necessary to run `lpsn pull_html` multiple times since downloading of LPSN pages can fail. Failed downloads are indicated in the *_failed.lst files. The `--skip_taxa_per_letter_dl` can be used to speed up additional runs of `pull_html`. There should be no failed downloads before proceeding with `lpsn parse_html`.

2. Download the `lpsn_gss_file` file from the Download section of the [LPSN website](https://lpsn.dsmz.de).

3. Generate metadata files from the LPSN website and GSS file:
```bash
gtdb_migration_tk lpsn parse_html --in_dir . -o parse_html/ --lpsn_gss_file lpsn_gss_2022-09-19.csv
```
   
 - WIP: remaining instructions under [[Obtain LPSN Nomenclatural Data]] need to be run after GTDB database is created

# Update NCBI FTP sync directory

1. Determine NCBI genomes that will comprise the next GTDB release: 

```bash
gtdb_migration_tk select_genomes -n assembly_summary_archaea_genbank.txt.gz assembly_summary_archaea_refseq.txt.gz assembly_summary_bacteria_genbank.txt.gz assembly_summary_bacteria_refseq.txt.gz -o /srv/db/gtdb/metadata/<release>/ncbi/select_genomes

gtdb_migration_tk select_genomes -n assembly_summary_fungi_genbank.txt.gz assembly_summary_fungi_refseq.txt.gz -o /srv/db/gtdb_fungi/metadata/<release>/ncbi/select_genomes
```

2. Sync NCBI prokaryotic (/srv/db/ncbi_ftp_sync/prok) and fungal (/srv/db/ncbi_ftp_sync/fungi) genomes that have been selected for inclusion in next GTDB release (from the  directory):

```bash
gtdb_migration_tk ncbi_genome_sync -g /srv/db/gtdb/metadata/<release>/ncbi/select_genomes/gtdb_selected_genomes.tsv.gz --root genomes --log ncbi_genome_sync-r<release>.log

gtdb_migration_tk ncbi_genome_sync -g /srv/db/gtdb_fungi/metadata/<release>/ncbi/select_genomes/gtdb_selected_genomes.tsv.gz --root genomes --log ncbi_genome_sync-r<release>.log
```

The sync includes removing any genomes that are no longer in GTDB, downloading new genomes, and updating files that have changed for existing genomes.

   > Note: NCBI [retired rsync on 1 June 2026](https://ncbiinsights.ncbi.nlm.nih.gov/2026/03/25/retire-rsync-support-ftp-downloads)

3. Retry genomes that failed to sync

Genome assemblies that failed to sync are given in the *.fail file. These should be manually inspected. Often these will be genomes that have been suppressed at NCBI and no longer have a complete set of data files on the NCBI FTP site. This will result in a HTTP 404 failure and such failures are acceptable. However, it is possible to have genomes that have failed unexpectedly (e.g. due to a temporary network error or exceeding NCBI's request rate limit). Syncing of such genomes should be retried using the --retry argument, e.g.:

```bash
gtdb_migration_tk ncbi_genome_sync --retry ncbi_genome_sync-r<release>.fail --root genomes --log ncbi_genome_sync-r<release>-retry.log
```

4. Verify integrity and re-fetch any corrupt genomes:

All genomes should sync with no failures reported (see *.fail file). Proper syncing should then be verified using:

```bash
gtdb_migration_tk ncbi_genome_sync -g /srv/db/gtdb/metadata/<release>/ncbi/select_genomes/gtdb_selected_genomes.tsv.gz --root genomes --verify-only -l gtdb_selected_genomes-r<release>-verify.log
```

Any genome with a file that does not match it's checksum will be reported in the *.bad file. This can happen due to bit rot or because a file has been accidently changed. For such genomes, the full genome directory can be deleted and then resynced, e.g.: 

```bash
gtdb_migration_tk ncbi_genome_sync --retry gtdb_selected_genomes-r<release>-verify.bad --root genomes --verify --delete -l gtdb_selected_genomes-r<release>-fix.log
```

Running `--verify-only` will also report any additional files found for a genome assembly in the *.extra file. These are files not required by GTDB and in general should no be present here as the NCBI sync is meant to be a mirror of files required by GTDB. Such files should be manually removed.

# Copy from NCBI FTP directory to GTDB directories

1. List all genome assemblies in the GenBank and RefSeq NCBI FTP directory:
```bash
gtdb_migration_tk list_genomes -g /srv/db/gtdb/metadata/<release>/ncbi/select_genomes/gtdb_selected_genomes.tsv.gz -d /srv/db/ncbi_ftp_sync/prok/genomes/all -o /srv/db/gtdb/metadata/<release>/ncbi/genome_dirs_ftp.tsv

gtdb_migration_tk list_genomes -g /srv/db/gtdb_fungi/metadata/<release>/ncbi/select_genomes/gtdb_selected_genomes.tsv.gz -d /srv/db/ncbi_ftp_sync/fungi/genomes/all -o /srv/db/gtdb_fungi/metadata/<release>/ncbi/genome_dirs_ftp.tsv
```

2. Copy genomes comprising the GTDB release:

```bash
gtdb_migration_tk update_genomes --ftp_directory /srv/db/ncbi_ftp_sync/prok/genomes --new_directory /srv/db/gtdb/genomes/ncbi/<release> --ftp_genome_dirs_file /srv/db/gtdb/metadata/<release>/ncbi/genome_dirs_ftp.tsv --old_genome_dirs_file /srv/db/gtdb/metadata/<prev_release>/ncbi/genome_dirs_ftp.tsv

gtdb_migration_tk update_genomes --ftp_directory /srv/db/ncbi_ftp_sync/fungi/genomes --new_directory /srv/db/gtdb_fungi/genomes/ncbi/<release> --ftp_genome_dirs_file /srv/db/gtdb_fungi/metadata/<release>/ncbi/genome_dirs_ftp.tsv --old_genome_dirs_file /srv/db/gtdb_fungi/metadata/<prev_release>/ncbi/genome_dirs_ftp.tsv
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
		