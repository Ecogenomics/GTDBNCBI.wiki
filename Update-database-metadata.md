GTDB metadata is stored in a PostgreSQL DB currently running on Nectar. 

Note: commands should be run from /srv/db/gtdb/metadata/<release>/processing

# Add new and updated genomes to the DB

GTDB DB information can be found in the GTDB Bitwarden account.

1. Create a duplicate of the current PostgreSQL database (on Nectar):
```bash
CREATE DATABASE <database_name> (e.g. database_name = gtdb_r237_dev)
```

2. Populate the newly created database with data from the previous version (e.g. gtdb_r232):
```bash
pg_dump -h <hostname> -p <port> -U <user> gtdb_<prev_release> -f ~/pg_dumps/gtdb_<prev_release>_duplicate.sql
psql -h <hostname> -p <port> -U <user> -d gtdb_<release>_dev -f ~/pg_dumps/gtdb_r<prev_release>_duplicate.sql
```

3. [Optional] Create PostgreSQL config file `.pg_service.conf` and password file `.pgpass` for accessing the DB by name:
> .pg_service.conf
```bash
[gtdb_<release>_dev]
host=<host>
port=<port>
dbname=gtdb_<release>_dev
user=<user>
```

> .pgpass
```bash
<host>:<port>gtdb_<release>_dev:<user>:<db_password>
```

4. Update the `genomes` table in the DB to reflect new, updated, and removed genomes in the latest release:
```bash
gtdb_migration_tk update_db --hostname <host> -u <user> -d <db_name> -p <password> -g ../../../genomes/ncbi/<release>/genome_dirs.tsv --report ../../../genomes/ncbi/<release>/report.log -f 2026-09-05 -o update_db -c 64 -l ./logs/update_db.log
```

Alternatively, if the PostgreSQL config and password files have been generated:
```bash
gtdb_migration_tk update_db --db_service gtdb_r<new>_dev -g ../../../genomes/ncbi/<release>/genome_dirs.tsv --report ../../../genomes/ncbi/<release>/report.log -f 2026-09-05 -o update_db -c 64 -l ./logs/update_db.log
```

The `-f` (`--ftp_download_date`) should reflect the data NCBI genome and assembly summary files were downloaded.

# Update metadata in DB

1. Import CheckM v1 and v2 estimates into the `metadata_genes` table:
```bash
gtdb_migration_tk update_checkm_db --db_service gtdb_r237_dev -f ./checkm/checkm.profiles.tsv.gz -q ./checkm/checkm.qa_sh100.tsv.gz -n ./checkm/checkm_not_assessed.tsv -o ./update_checkm_dbm -l ./logs/update_checkm_db.log

gtdb_migration_tk update_checkm2_db --db_service gtdb_r237_dev -f ./checkm2/checkm2.quality_report.tsv.gz -n ./checkm2/checkm2_not_assessed.tsv -o ./update_checkm2_dbm -l ./logs/update_checkm2_db.log
```

2. Create tables with metadata for all genomes:
```bash
gtdb_migration_tk create_tables -g ../../../genomes/ncbi/<release>/genome_dirs.tsv -o metadata_tables -v 138.2 -c 64 -l ./logs/create_tables.log
```

This creates the following tables: 
* `metadata_nt.tsv.gz`
* `metadata_gene.tsv.gz`
* `metadata_ssu_silva.tsv.gz`
* `metadata_lsu_silva.tsv.gz`
* `metadata_lsu_5S.tsv.gz`
* `metadata_ssu_silva_count.tsv.gz`
* `metadata_lsu_silva_count.tsv.gz`
* `metadata_lsu_5S_count.tsv.gz`
* `metadata_trna_count.tsv.gz`

3. Create NCBI specific metadata tables:
```bash
gtdb_migration_tk parse_ncbi_assemblies -n ../ncbi/assembly_summary_*.txt.gz -o metadata_tables -l ./logs/parse_ncbi_assemblies.log
```
This creates the `ncbi_assembly_summary.tsv.gz` metadata file.

```bash
gtdb_migration_tk parse_ncbi_dir -g ../../../genomes/ncbi/<release>/genome_dirs.tsv -o metadata_tables -c 64 -l ./logs/parse_ncbi_dir.log 
```

This creates the `ncbi_assembly_metadata.tsv.gz` metadata file.

```bash
gtdb_migration_tk parse_ncbi_genome_category -g ../../../genomes/ncbi/release237/genome_dirs.tsv -n ../ncbi/assembly_summary_*.txt.gz -o metadata_tables -c 64 -l ./logs/parse_ncbi_genome_category.log
```

This creates the `ncbi_genome_category.tsv.gz` metadata file.

```bash
gtdb_migration_tk ncbi_strains -g ../../../genomes/ncbi/<release>/genome_dirs.tsv -n ../ncbi/assembly_summary_*.txt.gz -o metadata_tables
-c 64 -l ./logs/ncbi_strains.log
```

This creates the `strain_summary_file.tsv.gz` metadata file along with `substrains.tsv` which lists identified substains, but is not directly used.

4. Import all metadata tables into the database:
```bash
gtdb_migration_tk update_metadata_db --db_service gtdb_r237_dev -i metadata_tables -l ./logs/update_metadata_db.log
```

# Add NCBI taxonomy to DB
Standardized and unfiltered NCBI taxonomy files are created during the initial data sync with NCBI. This information must be added to the GTDB DB:

```
gtdb_migration_tk update_ncbi_tax_db --db_service gtdb_r237_dev -n ../ncbi/taxonomy/standardised_taxonomy/ncbi_<release>_organism_names.tsv --filtered ../ncbi/taxonomy/standardised_taxonomy/ncbi_<release>_standardized.tsv --unfiltered ../ncbi/taxonomy/standardised_taxonomy/ncbi_<release>_unfiltered_taxonomy.tsv -o update_ncbi_tax_db -l ./logs/update_ncbitax_db.log
```
		
# Propagating GTDB taxonomy
The final GTDB taxonomy from the previous release should be propagated to this releases. This can be done as follows:

1. Get final GTDB metadata from previous release:
 * `wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/ar53_metadata.tsv.gz -O gtdb_<prev_release>_ar53_metadata.tsv.gz`
 * `wget https://data.ace.uq.edu.au/public/gtdb/data/releases/latest/bac120_metadata.tsv.gz  -O gtdb_<prev_release>_bac120_metadata.tsv.gz`

2. Determine genomes in current release that should be assigned a GTDB classification from the previous release:
```
gtdb_migration_tk propagate_gtdb_taxonomy --db_service gtdb_r237_dev --gtdb_metadata_prev gtdb_r232_ar53_metadata.tsv.gz gtdb_r232_bac120_metadata.tsv.gz -o propagate_gtdb_taxonomy -log ./logs/propagate_gtdb_taxonomy.log
```

This command recognizes when genomes have moved between RefSeq and GenBank, or have had a genome assembly version bump. It produces the files `gtdb_taxonomy_propagated.tsv.gz` and `gtdb_sp_reps_propagated.tsv.gz.

3. Add the propagated taxonomy information to the DB: 
```bash
gtdb_migration_tk update_propagated_tax --db_service gtdb_r237_dev -i ./propagate_gtdb_taxonomy  -l ./logs/update_propagated_tax.log
```

The command sets the GTDB taxonomy for all genomes that are shared between releases and sets the GTDB species representative flag for those genomes previously identified as a representative genome. This command should be run before assigning new genomes to representatives.

# Realign updated NCBI genomes
When updating the NCBI genomes, genomes that have been updated (i.e. GCF_000000.1 -> GCF_000000.2) needs to be realigned because all aligned markers have been removed.  
```
gtdb -r power realign_updated_genomes
```

# Align marker gene sets for new genomes
The bac120 (marker set 1) and ar53 (marker set 19) genes used for phylogenetic inference must be obtained and aligned with hmmsearch (v3.1b2) for new genomes:

***********TBD: NEED TO KNOW EXACT VERSION OF HMMSEARCH TO USE!

```bash
gtdb_migration_tk align_marker_genes --db_service gtdb_r237_dev --marker_sets 1 19 -g ../../../genomes/ncbi/release237/genome_dirs.tsv --new_genomes -o align_marker_genes -c 96 -l ./logs/align_marker_genes
``` 

### Setting GTDB domain for NCBI genomes

New genomes from NCBI may not yet have a designated domain under the GTDB taxonomy. Setting the GTDB domain is critical since this field is often used for filtering (e.g., to create archaeal and bacterial specific trees). The following script propagates the domain designated within the NCBI taxonomy to the GTDB domain field:

* `gtdb_migration_tk set_gtdb_domain --hostname <hostname> -u <user> -p <password> -d <db>`
Check the log to see the conflict of domain 
* `gtdb power taxonomy_check`

### Get Seqcode information
[[Seqcode parsing]]

### Parse LPSN, and NCBI 
[[Select Strains]]

Add type material information (gtdb_type_designation, gtdb_type_designation_sources, lpsn_priority_year, gtdb_type_species_of_genus) to database:
```
gtdb_migration_tk update_metadata_db --hostname <server> -u gtdb -p <password> -d gtdb_pierre_r214 --metadata_table gtdb_type_strain_summary.tsv --metadata_table_desc /srv/db/gtdb/metadata/metadata_type_material.desc.tsv -l /srv/db/gtdb/genomes/ncbi/release214/logs/update_metadata_db_type_strain.log
```

### Realign remaining marker sets for new genomes
`gtdb -t 50 tree create --ncbi_genomes --marker_set_ids 11,12,13,19 --no_tree --output /srv/home/uqpchaum/tmp_dir/gtdb_tree_temp_todel`
We need to compare compare_markers to make sure all markers are properly aligned
* `gtdb power compare_markers`

Marker sets 11, 12, 13 (these are the ribosomal sets) and marker set 19 (this is the new archaeal marker set with 53 genes). These marker sets will be used each release.



# Add surveillance genomes

NCBI holds a growing number of surveillance genomes. We don't analyse the genomes, but we store them to display on the website.

Extract the surveillance genomes from the assembly summary files:

```bash
mkdir -p surveillance_genomes
cd surveillance_genomes

grep -h surveillance \
    ../assembly_summary_bacteria_genbank.txt \
    ../assembly_summary_bacteria_refseq.txt \
    ../assembly_summary_archaea_genbank.txt \
    ../assembly_summary_archaea_refseq.txt \
    > surveillance_genomes_assembly_summary.txt

cut -f1 surveillance_genomes_assembly_summary.txt > surveillance_genomes_list.lst

gtdb_migration_tk add_surveillance_genomes \
    --hostname <hostname> -u <user> -p <password> \
    -d gtdb_release<release#>_temp \
    surveillance_genomes_list.lst
```

