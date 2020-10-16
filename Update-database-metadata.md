Metadata for NCBI genomes needs to be generated after syncing with RefSeq and GenBank. Most of this data is calculate external to the GTDB to improve efficiency. In general, scripts need to be run once for RefSeq and then again for GenBank.

Ideally, metadata would only be generated when required, but it some cases it is calculated _de novo_ for all genomes for simplicity. Some data should be calculate _de novo_ for all genomes on a regular bases. For example, 16S classification when there is a new Greengenes or SILVA database.

All scripts are in the _scripts_dev_ directory.

### Call genes on RefSeq and GenBank genomes
NCBI gene calling is very conservative. This can negatively impact the CheckM estimates and result in valid marker genes being missed. As such, genes are called _de novo_ using Prodigal:

**WARNING!!!!! We need to revisit this step. Genes should be called using the translation table indicated by NCBI as done in the `gtdb_protein_pipeline.py` script! The prodigal.py script needs to be updated to reflect this or the entire workflow moved over to use `gtdb_protein_pipeline.py`.**
**UPDATE `gtdb_protein_pipeline.py` is getting moved to gtdb_migration_Tk.**

```
module load biolib prodigal
gtdb_migration_tk prodigal -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/genome_dirs.tsv -c 30
```

### Search and Align HMMs:
```
module load pfam_search/0.1 hmmer/3.1b2 
```
It is important to get this version of hmmer to get the same annotations of previous versions.**

```
gtdb_migration_tk hmmsearch -r /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/report_gcf.log --db tigrfam -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/genome_dirs.tsv -c 30
gtdb_migration_tk hmmsearch -r /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/report_gcf.log --db pfam -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/genome_dirs.tsv -c 30
```

```
gtdb_migration_tk hmmsearch -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/genome_dirs.tsv -c 30 -d pfam -r /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/extra_gbk_report_gcf.log
gtdb_migration_tk hmmsearch -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/genome_dirs.tsv -c 30 -d tigrfam -r /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/extra_gbk_report_gcf.log
```


OPTIONAL:
You can run 
```
gtdb_migration_tk top_hit
``` 
to regenerate top_files without running hmmsearch first

### Generate Metadata:
generate metadata derived from nucleotide (e.g., GC) and protein (e.g., gene count) files:
```
gtdb_migration_tk metadata -g /srv/db/gtdb/genomes/ncbi/release98/genome_dirs.tsv -c 30
```

Identifies, extracts, and taxonomically classifies 16S and 23S rRNA genes in genomes against SILVA
  * check if a new version of SILVA has been released. If so, download this and update the rna_silva.py script to point to the new SILVA data and to store results in a new directory (i.e., currently rna_silva_132).
  * see [[Update Silva]]
  * need to run for 16S, 23S, and 5S rRNA genes
```
module load blast
gtdb_migration_tk rna_silva -v 138 -r ssu -g /srv/db/gtdb/genomes/ncbi/release<release#>/genome_dirs.tsv -c 30
```

Identifies, extracts, and taxonomically classifies 16S rRNA genes in genomes against the Living Tree Project (LTP)
  * check if a new version of LTP has been released. If so, download this and update the rna_ltp.py script to point to the new LTP data and to store results in a new directory (i.e., currently rna_ltp_132).
  * need to run for 16S    
````
gtdb_migration_tk rna_ltp -g /srv/db/gtdb/genomes/ncbi/release<release#>/refseq/genome_dirs.tsv --ltp_version 132 --ssu_version 138 -c 30
gtdb_migration_tk rna_ltp -g /srv/db/gtdb/genomes/ncbi/release<release#>/genbank/genome_dirs.tsv --ltp_version 132 --ssu_version 138 -c 30
````


* trnascan: identify tRNAs in genomes    
```
module load trnascan-se
gtdb_migration_tk trnascan -g /srv/db/gtdb/genomes/ncbi/release98/genome_dirs.tsv -c 30 
--gbk_bac_assembly_file /srv/db/gtdb/metadata/release98/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt 
--gbk_arc_assembly_file /srv/db/gtdb/metadata/release98/ncbi/taxonomy/assembly_summary_archaea_genbank.txt 
--rfq_arc_assembly_file /srv/db/gtdb/metadata/release98/ncbi/taxonomy/assembly_summary_archaea_refseq.txt 
--rfq_bac_assembly_file /srv/db/gtdb/metadata/release98/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt
```

### Estimate genome quality
The quality of new genomes can be estimated with CheckM. Estimates should be put in `/srv/whitlam/bio/db/gtdb/metadata/<release#>/checkm/`.

1. estimate genome quality for new genomes in RefSeq and GenBank:
```
module load biolib checkm
gtdb_migration_tk checkm -g /srv/db/gtdb/genomes/ncbi/<release#>/genbank/genome_dirs.tsv --report /srv/db/gtdb/genomes/ncbi/release<release#>/genbank/extra_gbk_report_gcf.log -o /srv/db/gtdb/metadata/release<release#>/checkm/genbank/ -c 40 -l /srv/db/gtdb/genomes/ncbi/release202/logs/check_genbank.log

gtdb_migration_tk checkm -g /srv/db/gtdb/genomes/ncbi/release<release#>/refseq/genome_dirs.tsv --report /srv/db/gtdb/genomes/ncbi/release<release#>/refseq/report_gcf.log -o /srv/db/gtdb/metadata/release<release#>/checkm/refseq/ -c 40 -l /srv/db/gtdb/genomes/ncbi/release202/logs/check_refseq.log

```

**OPTIONAL**
In between official releases, checkM may have been calculated for other releases ( i.e. in between R95 and 202, R98,200,201 have been processed)
So it's important to join the CheckM output files ( checkm.profiles,checkm.qa_sh100)

```
gtdb_migration_tk join_checkm -f /srv/db/gtdb/metadata/release98/checkm/refseq/checkm.profiles.tsv /srv/db/gtdb/metadata/release200/checkm/refseq/checkm.profiles.tsv /srv/db/gtdb/metadata/release201/checkm/refseq/checkm.profiles.tsv /srv/db/gtdb/metadata/release202/checkm/refseq/checkm.profiles.tsv -o /srv/db/gtdb/metadata/release202/checkm/join_releases/checkm_profile_refseq.tsv -l /srv/db/gtdb/metadata/release202/checkm/join_releases/join_checkm_refseq.log
```


### Add new genomes to the DB

With the CheckM profile generated, new and updated genomes can be pushed to the database.

1. Create a duplicate of the current database in PostgresQL:
```
CREATE DATABASE <_database_name_> (ie database_name = gtdb_release76)
```
2. Populate the new created database with the data from the previous version (ie gtdb_release75):
```
pg_dump -h <_hostname_> -p <_port_> -U <_user_> gtdb_release75 -f ~/pg_dumps/gtdb_release75_duplicate.sql
psql -h <_hostname_> -p <_port_> -U <_user_> -d gtdb_release76 -f ~/pg_dumps/gtdb_release75_duplicate.sql
```
3. Run the commands
```
gtdb_migration_tk update_db 
--hostname <hostname> -u <user>-p <password> -d <database> 
--path_to_log /srv/db/gtdb/metadata/release98/update_log 
-c gtdb/metadata/release98/checkm/refseq/checkm.profiles.tsv
-g gtdb/genomes/ncbi/release98/refseq/genome_dirs.tsv -f 2020-01-29 -r refseq --cpus 20

gtdb_migration_tk update_db 
--hostname <hostname> -u <user>-p <password> -d <database> 
--path_to_log /srv/db/gtdb/metadata/release98/update_log 
-c gtdb/metadata/release98/checkm/genbank/checkm.profiles.tsv
-g gtdb/genomes/ncbi/release98/genbank/genome_dirs.tsv -f 2020-01-29 -r genbank --cpus 20
```

### Realign updated NCBI genomes
When updating the NCBI genomes, genomes that have been updated (i.e. GCF_000000.1 -> GCF_000000.2) needs to be realigned because all aligned markers have been removed.  
```
gtdb -r power realign_updated_genomes
```

### Metadata

1. import CheckM estimates; you will need to export the metadata for the new release first (gtdb metadata export):
```
gtdb_migration_tk update_checkm_db --hostname <hostname> -u <user> -p <password> -d gtdb_release202_temp --checkm_profiles checkm/join_releases/checkm_profile_genbank.tsv -q checkm/join_releases/checkm_qa_sh100_genbank.tsv -m metadata_r202.tsv -l logs/update_checkm_db_genbank.log
```
2. create tables with metadata for all genomes:
```
gtdb_migration_tk create_tables -g /srv/db/gtdb/genomes/ncbi/release95/genome_dirs.tsv -o .
```
gtdb_migration_tk create_tables: creates the metadata_nt.tsv, metadata_gene.tsv, metadata_ssu_silva.tsv, metadata_lsu_silva.tsv,'metadata_lsu_5S.tsv, metadata_ssu_silva_count.tsv, metadata_lsu_silva_count.tsv, metadata_lsu_5S_count.tsv, and metadata_trna_count.tsv tables

3. create NCBI specific metadata tables
```

scripts_dev/ncbi_assembly_file_metadata.py /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_archaea_refseq.txt /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_archaea_genbank.txt ~/tmp_dir/update_gtdb_to_r95/r95_metadata.csv ncbi_assembly_summary.tsv
=> replaced with gtdb_migration_tk parse_assemblies

scripts_dev/ncbi_assembly_metadata.py /srv/db/gtdb/genomes/ncbi/release95/genbank/GCA/ ncbi_genbank_assembly_metadata.tsv
scripts_dev/ncbi_assembly_metadata.py /srv/db/gtdb/genomes/ncbi/release95/refseq/GCF/ ncbi_refseq_assembly_metadata.tsv
=> replaced with gtdb_migration_tk parse_ncbi_dir


scripts_dev/ncbi_strain_summary.py --assembly_summary_bacteria_genbank /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt --assembly_summary_archaea_genbank /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_archaea_genbank.txt --assembly_summary_bacteria_refseq /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt --assembly_summary_archaea_refseq /srv/db/gtdb/metadata/release95/ncbi/taxonomy/assembly_summary_archaea_refseq.txt --out_dir . --genome_dir_file /srv/db/gtdb/genomes/ncbi/release95/genome_dirs.tsv
```

4. import all metadata tables into the database:
```
gtdb_migration_tk update_metadata_db --hostname <hostname> -u <user> -p <password> -d gtdb_release202_temp -i /srv/db/gtdb/metadata/release<releasenumber>/metadata_tables/ --genome_list metadata_r202.tsv

metadata_add_to_database.py metadata_gene.tsv /srv/db/gtdb/metadata/metadata_gene.desc.tsv
metadata_add_to_database.py metadata_nt.tsv /srv/db/gtdb/metadata/metadata_nt.desc.tsv
metadata_add_to_database.py metadata_ssu_gg.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
metadata_add_to_database.py metadata_ssu_silva.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
metadata_add_to_database.py metadata_lsu_silva_23s.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
metadata_add_to_database.py metadata_lsu_5S.tsv /srv/db/gtdb/metadata/metadata_rna.table.desc.tsv
metadata_add_to_database.py metadata_ssu_silva_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
metadata_add_to_database.py metadata_lsu_silva_23s_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
metadata_add_to_database.py metadata_lsu_5S_count.tsv /srv/db/gtdb/metadata/metadata_ssu_count.desc.tsv
metadata_add_to_database.py metadata_ssu_silva.tsv /srv/db/gtdb/metadata/metadata_sequence.desc.tsv
metadata_add_to_database.py metadata_lsu_silva_23s.tsv /srv/db/gtdb/metadata/metadata_sequence.desc.tsv
metadata_add_to_database.py metadata_lsu_5S.tsv /srv/db/gtdb/metadata/metadata_sequence.desc.tsv
metadata_add_to_database.py metadata_trna_count.tsv /srv/db/gtdb/metadata/metadata_trna.desc.tsv
```
5. add NCBI metadata:
```
UPDATE metadata_taxonomy SET ncbi_type_material_designation = NULL
scripts_dev/metadata_add_to_database.py ncbi_assembly_summary.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv --genome_list r95_metadata.csv --gtdb_version gtdb_pierre

metadata_add_to_database.py strain_summary_file.txt /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv
metadata_add_to_database.py strain_summary_file.txt /srv/db/gtdb/metadata/metadata_ncbi_assembly_file.desc.tsv

scripts_dev/metadata_add_to_database.py ncbi_genbank_assembly_metadata.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv --genome_list ~/tmp_dir/update_gtdb_to_r95/r95_metadata.csv --gtdb_version gtdb_pierre
scripts_dev/metadata_add_to_database.py ncbi_refseq_assembly_metadata.tsv /srv/db/gtdb/metadata/metadata_ncbi_assembly.desc.tsv --genome_list ~/tmp_dir/update_gtdb_to_r95/r95_metadata.csv --gtdb_version gtdb_pierre --do_not_null_field

```
### Generate 7-rank NCBI taxonomy
NCBI taxonomy information should be placed in /srv/db/gtdb/metadata/<_release#_>/ncbi/taxonomy:

Using the taxdump.tar.gz, assembly_summary_refseq.txt and assembly_summary_genbank.txt downloaded previously:

1. Run the ncbi_taxonomy.py script to create summary files of the NCBI taxonomy file:
```
gtdb_migration_tk parse_ncbi_taxonomy -t 20190725/ --rb assembly_summary_bacteria_refseq.txt --ra assembly_summary_archaea_refseq.txt --gb assembly_summary_bacteria_genbank.txt --ga assembly_summary_archaea_genbank.txt -p ncbi_r95
```
2. Add NCBI organism names to database:
    * ncbi_add_organism_name_to_database.py ncbi_r<#>_organism_names.tsv --genome_list gtdb_metadata.tsv
3. Add standardized and unfiltered NCBI taxonomies to database:
    * ncbi_add_taxonomy_to_database.py ncbi_r<#>__standardized.tsv --genome_list gtdb_metadata.tsv
    * ncbi_add_unfiltered_taxonomy_to_database.py ncbi_r<#>_unfiltered_taxonomy.tsv --genome_list gtdb_metadata.tsv

### Parse LPSN,DSMZ,Straininfo and NCBI 
[[Select Strains]]
		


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

### Set genome categoryfield
Update the "ncbi_genome_category" field to indicate if a genome is marked as a MAG or SAG at NCBI:
```
 * ncbi_genome_category.py gtdb_r89_genome_paths.tsv ncbi_genome_category.tsv
 * metadata_add_to_database.py ncbi_genome_category.tsv /srv/db/gtdb/metadata/metadata_ncbi_genome_category.desc.tsv
```

### Select type genomes
1. Add strain summary
```
metadata_add_to_database.py gtdb_type_strain_summary.tsv /srv/db/gtdb/metadata/metadata_type_material.desc.tsv
```
2. Run GenomeTreeTk workflow for selecting type genomes
3. Add representative genomes and clustering information to the GTDB:
  * metadata_add_representatives_to_database.py cluster_named_types/gtdb_type_genome_clusters.tsv cluster_de_novo/gtdb_rep_genome_clusters.tsv

### Type genomes for species clusters

Each species in the GTDB is represented by a single type genome. Ideally, this is the type strain of the species as determined by consulting LPSN, DSMZ, and/or StrainInfo. When a genome from the type strain is not available, a proxytype is selected to act as the type genome for the species. 

1. Export metadata for genomes in the GTDB (should contain update NCBI taxonomy and type material information):
    * gtdb metadata export --format tab --output gtdb_r86_metadata.tsv
2. Run the GenomeTreeTk's _Select representative genomes_ workflow, e.g.:
    * genometreetk qc_genomes ...
    * genometreetk tree_gids ...
3. Update GTDB with proposed species assignments so this information is available for curation:
    * metadata_add_gtdb_proposed_species.py gtdb_user_clusters.tsv gtdb_ncbi
4. Update GTDB with representative information:
    * metadata_add_representatives_to_database.py gtdb_user_clusters.tsv gtdb_ncbi
5. Dump unfiltered MSA from GTDB:
    * gtdb -t 40 tree create --genome_batchfile gids_bac_validation.lst --marker_set_ids 1 --output bac_val --no_trim --guaranteed_batchfile gids_bac_validation.lst --prefix gtdb_r89_bac_val --no_tree --no_alignment --taxa_filter d__Bacteria
    * gtdb -t 40 tree create --genome_batchfile gids_ar_validation.lst --marker_set_ids 2 --output ar_val --no_trim --guaranteed_batchfile gids_ar_validation.lst --prefix gtdb_r89_ar_val --no_tree --no_alignment --taxa_filter d__Archaea
6. Trim the MSA using GTDB-Tk:
    * trim_msa.py --min_perc_aa 0 --msa gtdb_r89_bac_val_concatenated.faa --marker_list gtdb_r89_bac_val_markers_info.tsv --out_dir trim_msa
7. Infer tree with FastTree:
    * FastTreeMP -wag -log fasttree.log < ./trim_msa/filtered_msa.faa > gtdb_r89_bac.sh_support.tree
8. Calculate bootstraps:
    * genometreetk bootstrap gtdb_r89_bac_val.sh_support.tree ./trim_msa/filtered_msa.faa bootstrap -c 15
9. Root, decorate, and scale tree:
    * genometreetk outgroup ...
    * phylorank decorate ...
    * phylorank outliers ...

### Representative genomes [DEPRECATED]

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
