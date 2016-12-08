Metadata for NCBI genomes needs to be generated after syncing with RefSeq and GenBank. Most of this data is calculate external to the GTDB to improve efficiency. In general, scripts need to be run once for RefSeq and then again for GenBank.

Ideally, metadata would only be generated when required, but it some cases it is calculated _de novo_ for all genomes for simplicity. Some data should be calculate _de novo_ for all genomes on a regular bases. For example, 16S classification when there is a new Greengenes or SILVA database.

All scripts are in the scripts_dev directory.

### Call genes on RefSeq and GenBank genomes
NCBI gene calling is very conservative. This can negatively impact the CheckM estimates and result in valid marker genes being missed. As such, genes are called _de novo_ using Prodigal:
* module load biolib prodigal
* prodigal.py ./genbank/archaea -t 38
* prodigal.py ./genbank/bacteria -t 38
* prodigal.py ./refseq/archaea -t 38
* prodigal.py ./refseq/bacteria -t 38

### Estimate genome quality
The quality of new genomes can be estimated with CheckM. Estimates should be put in `/srv/whitlam/bio/db/gtdb/metadata/<release#>/checkm/`.

1. estimate genome quality for new genomes in RefSeq and GenBank:
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/refseq/archaea/ /srv/db/gtdb/genomes/ncbi/release#/refseq/report_gcf.log ./refseq/archaea -c 32
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/refseq/bacteria/ /srv/db/gtdb/genomes/ncbi/release#/refseq/report_gcf.log ./refseq/bacteria -c 32
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/genbank/archaea/ /srv/db/gtdb/genomes/ncbi/release#/refseq/report_gcf.log ./genbank/archaea -c 32
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/genbank/bacteria/ /srv/db/gtdb/genomes/ncbi/release#/refseq/report_gcf.log ./genbank/bacteria -c 32


### Add new genomes to the DB

With the CheckM profile generated, new and updated genomes can be pushed to the database.

1. Create a duplicate of the current database in PostgresQL:
    * CREATE DATABASE <_database_name_> (ie database_name = gtdb_release76)
2. Populate the new created database with the data from the previous version (ie gtdb_release75):
    * pg_dump -h <_hostname_> -p <_port_> -U <_user_> gtdb_release75 -f ~/pg_dumps/gtdb_release75_duplicate.sql
    * psql -h <_hostname_> -p <_port_> -U <_user_> -d gtdb_release76 -f ~/pg_dumps/gtdb_release75_duplicate.sql
3. In script_devs/ncbi_ftp_update/database_configuration folder, modify the [ConfigFTPUpdate](https://github.com/Ecogenomics/GTDBNCBI/blob/master/scripts_dev/ncbi_ftp_update/database_configuration/ConfigFTPUpdateTemplate.py) file to point to the new database:
    * GTDB_DB_NAME = "gtdb_release76"
4. In script_devs/ncbi_ftp_update folder:
    * python update_database.py --checkm_profile_new_genomes /srv/whitlam/bio/db/gtdb/metadata/release76/checkm/checkm.profiles.tsv --genome_dirs_file /srv/db/gtdb/genomes/ncbi/release76/refseq/genome_dirs.tsv --ftp_download_date 2016-05-17 --database refseq
    * python update_database.py --checkm_profile_new_genomes /srv/whitlam/bio/db/gtdb/metadata/release76/checkm/checkm.profiles.tsv --genome_dirs_file /srv/db/gtdb/genomes/ncbi/release76/genbank/genome_dirs.tsv --ftp_download_date 2016-05-17 --database genbank

### Metadata
1. import CheckM estimates; you will need to export the metadata for the new release first (gtdb metadata export):
    * ./metadata_add_checkm_ncbi_to_database.py checkm.profiles.tsv --genome_list metadata_r78.csv
2. Generate missing metadata:
    * pfam_search.py: runs Pfam HMMs over called genes
    * pfam_tophit.py: identify top hits to Pfam families
    * tigrfam.py: run TIGRfam HMMs over called genes
    * tigrfam_tophit.py: identify top hits to TIGRfam families
    * metadata_generate.py: generate metadata derived from nucleotide (e.g., GC) and protein (e.g., gene count) files
    * ssu.py: identifies, extracts, and taxonomically classifies 16S rRNA genes in genomes
3. create tables with metadata for all genomes:
    * metadata_create_tables.py: creates the metadata_nt.tsv, metadata_gene.tsv, metadata_ssu.gg_2013_08.tsv, metadata_ssu.silva_199_gg_taxa.tsv, and metadata_ssu_count.tsv tables
4. create NCBI specific metadata tables
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/genbank/archaea/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.gb_ar.tsv
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/genbank/bacteria/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.gb_bac.tsv
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/refseq/archaea/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.rs_ar.tsv
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/refseq/bacteria/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.rs_bac.tsv
    * ncbi_assembly_metadata.py /srv/db/gtdb/genomes/ncbi/release#/genbank/ ncbi_genbank_assembly_metadata.tsv
    * ncbi_assembly_metadata.py /srv/db/gtdb/genomes/ncbi/release#/refseq/ ncbi_refseq_assembly_metadata.tsv
5. import all metadata tables into the database:
    * metadata_add_to_database.py metadata_gene.tsv /srv/db/gtdb/metadata/metadata_gene.desc.tsv
    * metadata_add_to_database.py metadata_nt.tsv /srv/db/gtdb/metadata/metadata_nt.desc.tsv
    * metadata_add_to_database.py metadata_ssu_gg.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_ssu_silva.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_lsu_silva.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_ssu_silva_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
    * metadata_add_to_database.py metadata_lsu_silva_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
    * metadata_add_to_database.py metadata_lsu_silva.tsv /srv//db/gtdb/metadata/metadata_sequence.desc.tsv
    * metadata_add_to_database.py metadata_ssu_silva.tsv /srv//db/gtdb/metadata/metadata_sequence.desc.tsv
6. add NCBI metadata:
    * metadata_add_to_database.py ncbi_summary.gb_ar.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv
    * metadata_add_to_database.py ncbi_summary.gb_bac.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv
    * metadata_add_to_database.py ncbi_summary.rs_bac.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv
    * metadata_add_to_database.py ncbi_summary.rs_bac.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv	
    * metadata_add_to_database.py ncbi_genbank_assembly_metadata.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv
    * metadata_add_to_database.py ncbi_refseq_assembly_metadata.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv

### Generate 7-rank NCBI taxonomy
NCBI taxonomy information should be placed in /srv/db/gtdb/metadata/<_release#_>/ncbi/taxonomy:

1. Download and extract the latest NCBI taxonomy database:
    * ftp://ftp.ncbi.nih.gov/pub/taxonomy/taxdump.tar.gz
2. Download the latest RefSeq and GenBank assembly data:
    * ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/assembly_summary_refseq.txt
    * ftp://ftp.ncbi.nlm.nih.gov/genomes/genbank/assembly_summary_genbank.txt
3. Run the ncbi_taxonomy.py script to create an NCBI taxonomy file:
    * ncbi_taxonomy.py . assembly_summary_refseq.txt ncbi_taxonomy_refseq.tsv
    * ncbi_taxonomy.py . assembly_summary_genbank.txt ncbi_taxonomy_genbank.tsv
    * cat ncbi_taxonomy_refseq.tsv ncbi_taxonomy_genbank.tsv > ncbi_taxonomy.tsv
4. Convert this to a standard 7-rank taxonomy with the ncbi_standardized_taxonomy.py script:
    * ncbi_standardized_taxonomy.py ncbi_taxonomy.tsv ncbi_taxonomy.consistent.tsv ncbi_taxonomy.inconsistent.tsv
5. Add to database:
    * ncbi_add_taxonomy_to_database.py ncbi_taxonomy.consistent.tsv --genome_list gtdb_metadata.tsv
		
### NCBI type strains
1. Identify type strains in NCBI taxonomy:
    * ncbi_type_strains.py ./ncbi/taxonomy ncbi_type_strains.tsv
2. Get metadata for GTDB genomes: 
    * gtdb metadata export --output gtdb_metadata.tsv
3. Generate table indicating type stains:
    * ncbi_type_strain_metadata_table.py gtdb_metadata.tsv ncbi_type_strains.tsv ncbi_type_strain_table.tsv
4. Add to database:
    * ./metadata_add_to_database.py ncbi_type_strain_table.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv

### Scrape LPSN
1. Follow instructions at: http://wiki.ecogenomic.org/doku.php?id=gtdblite_static_files
2. Parse lpsn_parser output to generate 3 processed output files (lpsn_genera,lpsn_species,lpsn_strains):
    * metadata_lpsn.py lpsn_parser_file output_directory
3. Insert LPSN metadata into GTDB:
    * Change database in ConfigLPSNUPdate.py file to poin to new database
    * lpsn_to_database.py --lpsn_dir directory/to/lpsn/files

### Propagating GTDB taxonomy
The final GTDB taxonomy from the previous release should be propagated to new releases. This can be done as follows:

1. Get final GTDB metadata from previous release:
    * Load previous version of database
    * gtdb metadata export --output gtdb_metadata_prev.csv
2. Get initial metadata for current release:
    * Load current version of database
    * gtdb metadata export --output gtdb_metadata_cur.csv
3. Propagate over previous taxonomy were possible:
    * propagate_gtdb_taxonomy.py gtdb_metadata_prev.csv gtdb_metadata_cur.csv gtdb_taxonomy_cur_initial.tsv
    * metadata_add_taxonomy_to_database.py gtdb_taxonomy_r78_initial.tsv
4. Propagate over previous taxonomy for representative genomes:
    * track_representatives.py gtdb_metadata_prev.csv gtdb_taxonomy_cur_initial.tsv gtdb_rep_taxonomy.tsv
    * metadata_add_taxonomy_to_database.py gtdb_rep_taxonomy.tsv

**Note:** the _track_representatives.py_ script does a number of checks to see if the NCBI Accession number of representatives have changed either due to genomes moving from GenBank to Refseq (or vice versa), or due to a genome update (i.e., GB_GCA_000010365.1 to GB_GCA_000010365.2). This short of searching should probably be done in the _propagate_gtdb_taxonomy.py_ script and the _track_representaives.py_ script removed.

### Assign new NCBI genomes to representatives

New genomes from NCBI will not have GTDB taxonomy information and should be compared to the existing set of GTDB representatives. Genomes assigned to a representative automatically inherit the representative's GTDB taxonomy information. Genomes in the database without representative information are automatically compared to the set of representative genomes. 

1. Make sure the previous representative information is properly moved over to the new database.
2. Run any GTDB command that will cause representatives to be evaluated, e.g.:
    * gtdb metadata export --output gtdb_metadata.csv

### Setting GTDB domain for NCBI genomes

New genomes from NCBI may not yet have a designated domain under the GTDB taxonomy. Setting the GTDB domain is critical since this field is often used for filtering (e.g., to create archaeal and bacterial specific trees). The following script propagates the domain designated within the NCBI taxonomy to the GTDB domain field:

`>metadata_add_missing_gtdb_domain.py gtdb_metadata_cur.csv`
			
### Representative genomes
Initial GTDB representative genomes are being selected from RefSeq reference or representative genomes.

1. Export metadata for all genomes in the GTDB:
    * gtdb metadata export --output gtdb_metadata.csv
2. Update path/files specified in genometreetk.cfg of the GenomeTreeTk.
3. Select initial set of representative genomes from RefSeq:
    * genometreetk refseq_reps gtdb_metadata.csv exceptions.tsv refseq_reps.tsv
		
The _exceptions.tsv_ file should contain genomes that would be filtered due to their CheckM quality estimates, but are believed to actually be of high quality (e.g., endosymbionts). GenBank and User genomes should then be assigned to representatives based on AAI to either the canonical bacterial or archaeal alignment. Extremely poor-quality genomes are not considered since it will not be possible to reliably assign these to a representative.

1. Export canonical archaeal and bacterial alignments for genomes:
    * gtdb -t 32 tree create --all_genomes --marker_set_ids 1 --output ./bacteria  --no_alignment --no_tree --quality_threshold 20 --completeness_threshold 20 --contamination_threshold 100 --min_perc_aa -1 --min_perc_taxa -1 --consensus -1
    * gtdb -t 32 tree create --all_genomes --marker_set_ids 2 --output ./archaea --no_alignment --no_tree --quality_threshold 20 --completeness_threshold 20 --contamination_threshold 100 --min_perc_aa -1 --min_perc_taxa -1 --consensus -1
2. Select additional representatives from GenBank and User genomes:
    * genometreetk reps ./archaea/gtdb_concatenated.faa ./bacteria/gtdb_concatenated.faa refseq_reps.tsv gtdb_metadata.csv reps.tsv
2. Cluster remaining genomes to representatives:
    * genometreetk aai_cluster -c 48 ./archaea/gtdb_concatenated.faa ./bacteria/gtdb_concatenated.faa reps.tsv gtdb_metadata.csv clusters.tsv

Representative genomes can be added to the GTDB with:

1. metadata_add_representatives_to_database.py gtdb_metadata.csv clusters.tsv
		
====================================================================================================================
*_How update_database.py works:_

There are 3 files listing the records:
        dict_existing_records = that gets all records present in GTDB
        list_checkm_records = that gets all records present in the new CheckM File ( All new/updated genomes)
        genome_dirs_dict = that gets all records present in the latest GTDB folder ( from genome_dirs.tsv)

* For the following case:
    * New genomes:
        * Present in list_checkm_records but not in dict_existing_records
        * All info(genomes,path,sha256....) are inserted
    * New versions of the genomes:
        * Present in list_checkm_records and previous version in dict_existing_records
        * All info are updated
    * Existing genomes present in list_checkm_records:
        * This means that the protein.faa file has changed
        * All info are updated
    * Missing genomes:
        * Present in dict_existing_records  but not in genome_dirs_dict
        * Track this to warn users having those genomes in some lists
        * All info are removed
    * Existing genomes not present in list_checkm_records:
        * Those genomes are not new and do not have new pretein.faa file.
        * But it can happen that they have been moved to another specie/genus or even higher.
        * So the path need to be check to see if this is the same folder. If so file_path is updated
        * Basically this test need to be done to all records that are not part of the 4 first tests.
