Metadata for NCBI genomes needs to be generated after syncing with RefSeq and GenBank. Most of this data is calculate external to the GTDB to improve efficiency. In general, scripts need to be run once for RefSeq and then again for GenBank.

Ideally, metadata would only be generated when required, but it some cases it is calculated _de novo_ for all genomes for simplicity. Some data should be calculate _de novo_ for all genomes on a regular bases. For example, 16S classification when there is a new Greengenes or SILVA database.

All scripts are in the _scripts_dev_ directory.

### Call genes on RefSeq and GenBank genomes
NCBI gene calling is very conservative. This can negatively impact the CheckM estimates and result in valid marker genes being missed. As such, genes are called _de novo_ using Prodigal:
* module load biolib prodigal
* prodigal.py ./genbank/archaea -t 38
* prodigal.py ./genbank/bacteria -t 38
* prodigal.py ./refseq/archaea -t 38
* prodigal.py ./refseq/bacteria -t 38

### Search and Align HMMs:
*  module load pfam_search/0.1 hmmer
* pfam_search.py: runs Pfam HMMs over called genes
* pfam_tophit.py: identify top hits to Pfam families
* tigrfam.py: run TIGRfam HMMs over called genes
* tigrfam_tophit.py: identify top hits to TIGRfam families
* metadata_generate.py: generate metadata derived from nucleotide (e.g., GC) and protein (e.g., gene count) files
* rna.py: identifies, extracts, and taxonomically classifies 16S and 23S rRNA genes in genomes against SILVA
  * check if a new version of SILVA has been released. If so, download this and update the rna.py script to point to the new SILVA data and to store results in a new directory (i.e., currently rna_silva_132).
  * need to run for 16S, 23S, and 5S rRNA genes
* trnascan.py: identify tRNAs in genomes
* trnascan_user_genomes.py: identify tRNAs in User genomes

### Estimate genome quality
The quality of new genomes can be estimated with CheckM. Estimates should be put in `/srv/whitlam/bio/db/gtdb/metadata/<release#>/checkm/`.

1. estimate genome quality for new genomes in RefSeq and GenBank:
    * * module load biolib checkm
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/refseq/archaea/ /srv/db/gtdb/genomes/ncbi/release#/refseq/report_gcf.log ./refseq/archaea -c 32
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/refseq/bacteria/ /srv/db/gtdb/genomes/ncbi/release#/refseq/report_gcf.log ./refseq/bacteria -c 32
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/genbank/archaea/ /srv/db/gtdb/genomes/ncbi/release#/genbank/extra_gbk_report_gcf.log ./genbank/archaea -c 32
    * checkm_lineage_ms.py /srv/db/gtdb/genomes/ncbi/release#/genbank/bacteria/ /srv/db/gtdb/genomes/ncbi/release#/genbank/extra_gbk_report_gcf.log ./genbank/bacteria -c 32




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

### Realign updated NCBI genomes
When updating the NCBI genomes, genomes that have been updated (i.e. GCF_000000.1 -> GCF_000000.2) needs to be realigned because all aligned markers have been removed.  
* gtdb -r power realign_updated_genomes

### Metadata
1. import CheckM estimates; you will need to export the metadata for the new release first (gtdb metadata export):
    * ./metadata_add_checkm_ncbi_to_database.py checkm.profiles.tsv --genome_list metadata_r78.csv
2. create tables with metadata for all genomes:
    * metadata_create_tables.py: creates the metadata_nt.tsv, metadata_gene.tsv, metadata_ssu_silva.tsv, metadata_lsu_silva.tsv,'metadata_lsu_5S.tsv, metadata_ssu_silva_count.tsv, metadata_lsu_silva_count.tsv, metadata_lsu_5S_count.tsv, and metadata_trna_count.tsv tables
3. create NCBI specific metadata tables
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/genbank/archaea/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.gb_ar.tsv
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/genbank/bacteria/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.gb_bac.tsv
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/refseq/archaea/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.rs_ar.tsv
    * ncbi_assembly_file_metadata.py /srv/db/ncbi/from_ftp/genomes/refseq/bacteria/assembly_summary.txt gtdb_metadata.tsv ncbi_summary.rs_bac.tsv
    * ncbi_assembly_metadata.py /srv/db/gtdb/genomes/ncbi/release#/genbank/ ncbi_genbank_assembly_metadata.tsv
    * ncbi_assembly_metadata.py /srv/db/gtdb/genomes/ncbi/release#/refseq/ ncbi_refseq_assembly_metadata.tsv
    * ncbi_strain_summary.py --genome_dir_file /srv/db/gtdb/genomes/ncbi/release83/refseq/genome_dirs.tsv --out_dir output_directory --header refseq
    * ncbi_strain_summary.py --genome_dir_file /srv/db/gtdb/genomes/ncbi/release83/genbank/genome_dirs.tsv --out_dir output_directory --header genbank
    * ncbi_check_strains.py --refseq_summary refseq_summary_file.txt --genbank_summary refseq_summary_file.txt --out_dir output_dir ( _NOTE_: the output of this script needs to be manually checked)

4. import all metadata tables into the database:
    * metadata_add_to_database.py metadata_gene.tsv /srv/db/gtdb/metadata/metadata_gene.desc.tsv
    * metadata_add_to_database.py metadata_nt.tsv /srv/db/gtdb/metadata/metadata_nt.desc.tsv
    * metadata_add_to_database.py metadata_ssu_gg.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_ssu_silva.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_lsu_silva_23s.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_lsu_5S.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
    * metadata_add_to_database.py metadata_ssu_silva_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
    * metadata_add_to_database.py metadata_lsu_silva_23s_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
    * metadata_add_to_database.py metadata_lsu_5S_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
    * metadata_add_to_database.py metadata_ssu_silva.tsv /srv/db/gtdb/metadata/metadata_sequence.desc.tsv
    * metadata_add_to_database.py metadata_lsu_silva_23s.tsv /srv/db/gtdb/metadata/metadata_sequence.desc.tsv
    * metadata_add_to_database.py metadata_lsu_5S.tsv /srv/db/gtdb/metadata/metadata_sequence.desc.tsv
    * metadata_add_to_database.py metadata_trna_count.tsv /srv/db/gtdb/metadata/metadata_trna.desc.tsv

5. add NCBI metadata:
    * metadata_add_to_database.py ncbi_summary.gb_ar.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv
    * metadata_add_to_database.py ncbi_summary.gb_bac.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv
    * metadata_add_to_database.py ncbi_summary.rs_bac.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv
    * metadata_add_to_database.py ncbi_summary.rs_bac.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv

    * metadata_add_to_database.py strain_identifiers.txt /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv
    * metadata_add_to_database.py ncbi_genbank_assembly_metadata.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv
    * metadata_add_to_database.py ncbi_refseq_assembly_metadata.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv

### Generate 7-rank NCBI taxonomy
NCBI taxonomy information should be placed in /srv/db/gtdb/metadata/<_release#_>/ncbi/taxonomy:

Using the taxdump.tar.gz,assembly_summary_refseq.txt and assembly_summary_genbank.txt downloaded previously:

3. Run the ncbi_taxonomy.py script to create an NCBI taxonomy file:
    * ncbi_taxonomy.py . assembly_summary_refseq.txt ncbi_taxonomy_refseq.tsv ncbi_org_name_refseq.tsv
    * ncbi_taxonomy.py . assembly_summary_genbank.txt ncbi_taxonomy_genbank.tsv ncbi_org_name_genbank.tsv
    * cat ncbi_taxonomy_refseq.tsv ncbi_taxonomy_genbank.tsv > ncbi_taxonomy.tsv
    * cat ncbi_org_name_refseq.tsv ncbi_org_name_genbank.tsv > ncbi_org_name.tsv
5. Add NCBI organism names to database:
    * ncbi_add_organism_name_to_database.py ncbi_org_name.tsv
5. Convert this to a standard 7-rank taxonomy with the ncbi_standardized_taxonomy.py script:
    * ncbi_standardized_taxonomy.py ncbi_taxonomy.tsv ncbi_taxonomy.consistent.tsv ncbi_taxonomy.inconsistent.tsv
6. Add to database:
    * ncbi_add_taxonomy_to_database.py ncbi_taxonomy.consistent.tsv --genome_list gtdb_metadata.tsv
6. Add to database:
    * ncbi_add_unfiltered_taxonomy_to_database.py ncbi_taxonomy.tsv --genome_list gtdb_metadata.tsv

### Parse LPSN,DSMZ,Straininfo and NCBI 
[[Select Strains]]
		
### NCBI type strains (DEPRECATED)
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
4. Update type_material table

### Scrape DSMZ
1. Run the script scripts_dev/dsmz_scrape/dsmz_api_scraper.py test_out to generate 3 files (dsmz_genera,dsmz_species,dsmz_strains):
    * scripts_dev/dsmz_scrape/dsmz_api_scraper.py out_directory
This script requires a login to connect to the DSMZ API and few special python library (unidecode and requests).
2. Insert DSMZ metadata into GTDB:
    * Change database in ConfigDSMZUPdate.py file to point to new database
    * dsmz_to_database.py --dsmz_dir directory/to/dsmz/files
4. Update type_material table

### Scrape Straininfo
1. Run the script scripts_dev/straininfo_scraper/straininfo_scraper_html.py to generate 1 files
    * straininfo_scraper_html.py ./straininfo_strains.tsv (Double check that var. has been replace to subsp.)
2. Insert Straininfo metadata into GTDB:
    * Change database in ConfigSTINFOUPdate.py file to point to new database
    * straininfo_to_database.py --straininfo_dir directory/to/straininfo/files
4. Update type_material table

### Update type_material table
1. Log into the postgres database
2. Drop the existing type_material table:
    * DROP TABLE IF EXISTS `type_material_information`;
3. Populate the new table:
    * CREATE TABLE type_material_information AS
      select id, select_lpsn_strains(m4.ncbi_organism_name,m4.ncbi_strain_identifiers) as lpsn_strains,
		select_dsmz_strains(m4.ncbi_organism_name,m4.ncbi_strain_identifiers) as dsmz_strains,
		select_straininfo_strains(m4.ncbi_organism_name,m4.ncbi_strain_identifiers) as straininfo_strains
     FROM genomes
	LEFT JOIN metadata_taxonomy as m3 USING (id)
	LEFT JOIN metadata_ncbi as m4 USING (id)
	WHERE ( genome_source_id != 1 and (m4.ncbi_organism_name <> '') IS TRUE and (m4.ncbi_strain_identifiers <> '') IS 
        TRUE )
     WITH DATA;
     ALTER TABLE "type_material_information" ADD PRIMARY KEY (id);

### Propagating GTDB taxonomy
The final GTDB taxonomy from the previous release should be propagated to new releases. This can be done as follows:

1. Get final GTDB metadata from previous release:
    * Load previous version of database
    * gtdb metadata export --output gtdb_metadata_prev.csv
2. Get initial metadata for current release:
    * Load current version of database
    * gtdb metadata export --output gtdb_metadata_cur.csv
3. Propagate over previous taxonomy were possible:
    * propagate_gtdb_taxonomy.py gtdb_metadata_prev.csv gtdb_metadata_cur.csv gtdb_taxonomy_propagate.tsv gtdb_rep_ids.txt
    * metadata_add_taxonomy_to_database.py gtdb_taxonomy_propagate.tsv
    * gtdb -r metadata import --table metadata_taxonomy --field gtdb_representative --type BOOLEAN --metadatafile gtdb_rep_ids.txt

The last command marks GTDB representatives with modified NCBI Accession numbers in the database. This should be done before assigning new NCBI genomes to representatives.

### Setting GTDB domain for NCBI genomes

New genomes from NCBI may not yet have a designated domain under the GTDB taxonomy. Setting the GTDB domain is critical since this field is often used for filtering (e.g., to create archaeal and bacterial specific trees). The following script propagates the domain designated within the NCBI taxonomy to the GTDB domain field:

* `>set_gtdb_domain_from_ncbi_taxonomy.py`
* `>gtdb power taxonomy_check`
		
### Representative genomes

GTDB representatives are selected based on their estimated genome quality, qualitative quality information at NCBI (e.g., elected as a "reference" genomes), and the Mash distance between genomes. The Mash distance provides a good approximation for ANI.

1. Export metadata for all genomes in the GTDB (should contain updated NCBI taxonomy,type material information, and propagated representative information):
    * gtdb metadata export --output gtdb_r80_metadata.csv
2. Calculate Mash distance between all GTDB genomes (~24 hours):
    * put results in /srv/db/gtdb/metadata/<release#>/mash
    * gtdb power genome_paths --output genome_paths.tsv
    * mash_distances.py genome_paths.tsv . -t 38
3. Select representative genomes from named GTDB species (~11,000 genomes):
    * genometreetk dereplicate r86_20180328.csv gtdb_r83_reps.tsv endosymbiants_trusted.tsv uba_genomes.tsv gtdb_r86_derep.tsv
    * the _endosymbiants_trusted.tsv_ file should contain genomes that would be filtered due to their CheckM quality estimates, but are believed to actually be of high quality (e.g., endosymbionts). 
4. Greedily select additional representatives that are from unnamed species or that fail to satisfy the Mash distance thresholds:
    * genometreetk reps gtdb_r86_derep.tsv r86_20180328.csv gtdb_r83_reps.tsv uba_genomes.tsv ../mash/gtdb_mash_dist.tsv genome_paths.tsv gtdb_r86_reps.tsv
5. Assign remaining genomes to representatives:
    * genometreetk cluster gtdb_r86_reps.tsv r86_20180328.csv ../mash/gtdb_mash_dist.tsv genome_paths.tsv gtdb_r86_clusters.tsv
		
The new representative genomes and clustering information can be added to the GTDB with:
* metadata_add_representatives_to_database.py gtdb_r86_clusters.tsv

Taxonomic information for clusters should now be propagated:
* set_gtdb_taxonomy_to_reps.py

There still seems to be an issue with the domain field not being set correctly, so:
* set_gtdb_domain_from_ncbi_taxonomy.py
* gtdb power taxonomy_check

Compare representatives between the current and previous release:
  * genometreetk rep_compare gtdb_r86_metadata.final.csv gtdb_r83_metadata.final.csv

Both these metadata files should contain the representatives and associated GTDB taxonomy that is to be compared. Generally, this will be the metadata from the final version of the previous GTDB release and the metadata contained in the current database immediately following the above steps.
		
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
