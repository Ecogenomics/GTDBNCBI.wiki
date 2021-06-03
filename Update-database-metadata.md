Metadata for NCBI genomes needs to be generated after syncing with RefSeq and GenBank. Most of this data is calculate external to the GTDB to improve efficiency. In general, scripts need to be run once for RefSeq and then again for GenBank.

Ideally, metadata would only be generated when required, but it some cases it is calculated _de novo_ for all genomes for simplicity. Some data should be calculate _de novo_ for all genomes on a regular bases. For example, 16S classification when there is a new Greengenes or SILVA database.

All scripts are in the _scripts_dev_ directory.

### Call genes on RefSeq and GenBank genomes
NCBI gene calling is very conservative. This can negatively impact the CheckM estimates and result in valid marker genes being missed. As such, genes are called _de novo_ using Prodigal:

**WARNING!!!!! We need to revisit this step. Genes should be called using the translation table indicated by NCBI as done in the `gtdb_protein_pipeline.py` script! The prodigal.py script needs to be updated to reflect this or the entire workflow moved over to use `gtdb_protein_pipeline.py`.**
**UPDATE `gtdb_protein_pipeline.py` is getting moved to gtdb_migration_Tk.**

```
module load biolib prodigal
gtdb_migration_tk prodigal -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/genome_dirs.tsv -c 30 -l logs/prodigal.log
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
gtdb_migration_tk metadata -g /srv/db/gtdb/genomes/ncbi/release204/genome_dirs.tsv -c 30 -l logs/gtdb_metadata.log
```

Identifies, extracts, and taxonomically classifies 16S and 23S rRNA genes in genomes against SILVA
  * check if a new version of SILVA has been released. If so, download this and update the rna_silva.py script to point to the new SILVA data and to store results in a new directory (i.e., currently rna_silva_132).
  * see [[Update Silva]]
  * need to run for 16S, 23S, and 5S rRNA genes
```
module load blast
gtdb_migration_tk rna_silva -v 138 -r ssu -g /srv/db/gtdb/genomes/ncbi/release<release#>/genome_dirs.tsv -c 30 -l logs/rna_silva_138_ssu.log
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

gtdb_migration_tk parse_assemblies --rb /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt --ra /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_archaea_refseq.txt --gb /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt --ga /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_archaea_genbank.txt -l ~/tmp_dir/migration_tk_pycharm_tmp/metadata_r202.tsv -o ncbi_assembly_summary.tsv

gtdb_migration_tk parse_ncbi_dir -g /srv/db/gtdb/genomes/ncbi/release202/genome_dirs.tsv -o ncbi_assembly_metadata.tsv


gtdb_migration_tk ncbi_strains --assembly_summary_bacteria_genbank /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt --assembly_summary_archaea_genbank /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_archaea_genbank.txt --assembly_summary_bacteria_refseq /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt --assembly_summary_archaea_refseq /srv/db/gtdb/metadata/release202/ncbi/taxonomy/assembly_summary_archaea_refseq.txt --out_dir . --genome_dir_file /srv/db/gtdb/genomes/ncbi/release202/genome_dirs.tsv -l /srv/db/gtdb/genomes/ncbi/release202/logs/ncbi_strains.log
```

4. import all metadata tables into the database:
```
UPDATE metadata_taxonomy SET ncbi_type_material_designation = NULL
gtdb_migration_tk update_metadata_db --hostname <hostname> -u <user> -p <password> -d gtdb_release202_temp -i /srv/db/gtdb/metadata/release<releasenumber>/metadata_tables/ --genome_list metadata_r202.tsv

```

### Generate 7-rank NCBI taxonomy
NCBI taxonomy information should be placed in /srv/db/gtdb/metadata/<_release#_>/ncbi/taxonomy:

Using the taxdump.tar.gz, assembly_summary_refseq.txt and assembly_summary_genbank.txt downloaded previously:

1. Run the ncbi_taxonomy.py script to create summary files of the NCBI taxonomy file:
```
gtdb_migration_tk parse_ncbi_taxonomy -t 20190725/ --rb assembly_summary_bacteria_refseq.txt --ra assembly_summary_archaea_refseq.txt --gb assembly_summary_bacteria_genbank.txt --ga assembly_summary_archaea_genbank.txt -p ncbi_r95
```
2. Add Information to the database:
```
gtdb_migration_tk update_ncbitax_db --hostname <hostname> -u <user> -p <password> -d <db> -o ncbi_r202_organism_names.tsv --genome_list /srv/home/uqpchaum/tmp_dir/migration_tk_pycharm_tmp/metadata_r202.tsv --filtered ncbi_r202_standardized.tsv --unfiltered ncbi_r202_unfiltered_taxonomy.tsv
```


		


### Propagating GTDB taxonomy
The final GTDB taxonomy from the previous release should be propagated to new releases. This can be done as follows:

1. Get final GTDB metadata from previous release:
    * Load previous version of database
    * gtdb metadata export --output gtdb_metadata_prev.csv
2. Get initial metadata for current release:
    * Load current version of database
    * gtdb metadata export --output gtdb_metadata_cur.csv
3. Propagate over previous taxonomy were possible:
```
gtdb_migration_tk propagate_gtdb_taxonomy --gtdb_metadata_prev metadata_r95.tsv --gtdb_metadata_cur metadata_r202_20201020.tsv --taxonomy_file gtdb_taxonomy_propagate.tsv --rep_file gtdb_rep_ids.txt --log propagate_taxonomy/propagate.log
gtdb_migration_tk update_propagated_tax --hostname <hostname> -u <user> -p <password> -d <db> --taxonomy_file gtdb_taxonomy_propagate.tsv --rep_id_file gtdb_rep_ids.txt -l update_taxonomy.log
```

The last command marks GTDB representatives with modified NCBI Accession numbers in the database. This should be done before assigning new NCBI genomes to representatives.

### Setting GTDB domain for NCBI genomes

New genomes from NCBI may not yet have a designated domain under the GTDB taxonomy. Setting the GTDB domain is critical since this field is often used for filtering (e.g., to create archaeal and bacterial specific trees). The following script propagates the domain designated within the NCBI taxonomy to the GTDB domain field:

* `>gtdb_migration_tk set_gtdb_domain --hostname <hostname> -u <user> -p <password> -d <db>`
Check the log to see the conflict of domain 
* `>gtdb power taxonomy_check`


### Set genome categoryfield
Update the "ncbi_genome_category" field to indicate if a genome is marked as a MAG or SAG at NCBI:
```
 * gtdb_migration_tk ncbi_genome_category -g ncbi/taxonomy/assembly_summary_genbank_20201022.txt -r ncbi/taxonomy/assembly_summary_refseq.txt -p /srv/db/gtdb/genomes/ncbi/release202/genome_dirs.tsv -o category_field/ncbi_genome_category.tsv -l category_field/ncbi_genome_category.log
 * gtdb_migration_tk update_metadata_db --hostname <hostname> -u <user> -p <password> -d gtdb_release202_temp -f ncbi_genome_category.tsv --metadata_table_desc /srv/db/gtdb/metadata/metadata_ncbi_genome_category.desc.tsv
```

### Parse LPSN, DSMZ, and NCBI 
[[Select Strains]]

Add type material information (gtdb_type_designation, gtdb_type_designation_sources, lpsn_priority_year, gtdb_type_species_of_genus) to database:
```
gtdb_migration_tk update_metadata_db --hostname <hostname> -u <user> -p <password> -d gtdb_release202_temp -f gtdb_type_strain_summary.tsv --metadata_table_desc /srv/db/gtdb/metadata/metadata_type_material.desc.tsv 
```

### Realign all markers for new genomes
`gtdb -t 50 tree create --ncbi_genomes --marker_set_ids 1,2 --no_tree --output /srv/home/uqpchaum/tmp_dir/gtdb_tree_temp_todel`
We need to compare compare_markers to make sure all markers are properly aligned
* `>gtdb power compare_markers`

**(Note by DHP on Dec. 1, 2020)** Pierre, can we also do marker sets 11, 12, 13 (these are the ribosomal sets) and marker set 19 (this is the new archaeal marker set with 53 genes)? These marker sets will be used each release.

### Add surveillance genomes
There is more and more surveillance genomes in NCBI. We do not analyse those genomes but need to store them to show on the website
Get the list of surveillance genomes with 
`grep -h surveillance assembly_summary_bacteria_genbank.txt assembly_summary_bacteria_refseq.txt assembly_summary_archaea_genbank.txt assembly_summary_archaea_refseq.txt > surveillance_genomes/surveillance_genomes_assembly_summary.txt`
`cut -f 1 surveillance_genomes_assembly_summary.txt > surveillance_genomes_list.lst`
`gtdb_migration_tk add_surveillance_genomes --hostname <hostname> -u <user> -p <password> -d gtdb_release202_temp surveillance_genomes_list.lst`

## Updating and selecting new GTDB species representative genomes

Updating and selecting new GTDB species representatives is done using the [GTDB Species Cluster Toolkit](https://github.com/Ecogenomics/gtdb-species-clusters). It consists of a number of steps which need to be done in serial and may require manual intervention to resolve challenging cases not currently covered by the implemented methodology. Such cases are indicated as warnings or errors in the output log of each step and may result in a specific output file which can be used to further understand the underlying issue. 

Once the GTDB species clusters are established, a new [curation tree can be inferred](https://github.com/Ecogenomics/GTDBNCBI/wiki/Infer-and-decorate-tree-for-new-release) for the species representatives and this tree provided to the curation team for manual curation of taxa above the rank of species. The curation team may also update the name (but not the representative genome) of species clusters based on the latest taxonomic opinion as expressed in published literature. Once manual curation is finished a set of post-curation validation steps have been implemented to identify common issues. It is typical for some issues to arise during validation and these must be resolved before publishing the GTDB.

### Establishing GTDB species clusters

Species clusters are updated by running all the commands beginning with a `u` in the order specified in the CLI help menu for the [GTDB Species Cluster Toolkit](https://github.com/Ecogenomics/gtdb-species-clusters). This workflow should be performed in the directory `/srv/db/gtdb/metadata/<gtdb_release>/representatives/sp_cluster_update` as follows:

1. **u_new_genomes**: identify new and updated genomes in current GTDB release
- `gtdb_species_clusters u_new_genomes gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv assembly_summary_genbank.txt u_new_genomes`
- good sanity checks are to ensure the number of lost GTDB representatives and genomes without GTDB metadata as indicated in the log file are both low (say, <50) and that the number of new genomes corresponds to expectations
2. **u_qc_genomes**: quality check new and updated genomes
- `gtdb_species_clusters u_qc_genomes gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv assembly_summary_genbank.txt gtdb_r202_domain_report.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/qc_exceptions.tsv ../ledgers/ncbi_env_bioprojects.tsv u_qc_genomes`
- the ledgers are stored on OneDrive in the `ledgers` directory
- the `domain report` is generated with the GTDB CLI: `gtdb power domain_report`
- the log file will report any cases where the GTDB domain report, GTDB taxonomy, and NCBI taxonomy disagree. It is critical that the GTDB taxonomy indicate the correct domain as this will be used to determine which domain level tree the genome belongs in. If there is uncertainty the genome should be added to the qc_exceptions ledger and the `Include in tree` field for the genome set to FALSE.
3. **u_gtdbtk**: perform initial classification of new and updated genomes using GTDB-Tk
- `gtdb_species_clusters u_gtdbtk ./u_new_genomes/genomes_new_updated.tsv ./u_qc_genomes/qc_passed.tsv u_gtdbtk -c 64`
- GTDB-Tk results are used as the initial GTDB assignment for new genomes. This helps with manual curation since the majority of new genomes now have correct GTDB classifications.
4. **u_lpsn_rna_types**: identify type genomes based on type 16S rRNA sequences indicated at LPSN
- `gtdb_species_clusters u_lpsn_rna_types ../../lpsn/processed_lpsn_data_v3.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ../ledgers/gtdb_type_strains.tsv ../ledgers/gtdb_untrustworthy_type_genomes.tsv u_lpsn_rna_types -c 48`
- the processed_lpsn_data_v3.tsv file should be in the `metadata/lpsn` directory
- genome in the output table `lpsn_ssu_type_genomes.tsv` where the `Is GTDB type genomes` is FALSE should be added to the `gtdb_type_strains` ledger unless there is conflicting evidence suggesting the genome is not in fact not the type strain of the species despite having a type 16S sequence 
5. **u_resolve_types**: resolve cases where a species has multiple genomes assembled from the type strain
- `gtdb_species_clusters u_resolve_types gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ltp_132_taxonomy.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/gtdb_untrustworthy_type_genomes.tsv ../ledgers/ncbi_env_bioprojects.tsv u_resolve_types --ani_cache_file ani_cache.tsv -c 96`
- the `ltp_132_taxonomy.tsv` file can be found in `/srv/db/silva/ltp/132`, but should be updated to reflect the latest data on the [LTP website](https://imedea.uib-csic.es/mmg/ltp/)
6. **u_rep_changes**: identify lost, updated, reassigned, and unchanged species representatives
- `gtdb_species_clusters u_rep_changes gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv ./u_new_genomes/genomes_new_updated.tsv ./u_qc_genomes/qc_passed.tsv ./u_gtdbtk/gtdbtk_classify.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ../ledgers/gtdb_disband_cluster.tsv ../ledgers/gtdb_type_strains.20201029.tsv ../ledgers/ncbi_env_bioprojects.tsv u_rep_changes`
- warnings should be investigated and appopriate action taken though admittedly some of these have proven extremely hard to understand (e.g. reassignment of G000817735 in GTDB R202)
7. **u_rep_actions**: perform initial actions required for modified representatives
- `gtdb_species_clusters u_rep_actions ./u_rep_changes/rep_change_summary.tsv gtdb_r95_metadata.tsv gtdb_r95_genome_paths.with_uba.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_new_genomes/genomes_new_updated.tsv ./u_qc_genomes/qc_passed.tsv ./u_gtdbtk/gtdbtk_classify.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/species_priority.20201126.tsv ../ledgers/genus_priority.tsv ../ledgers/ncbi_env_bioprojects.tsv lpsn_gss_2020-11-24.csv u_rep_actions --ani_cache_file ani_cache.tsv -c 96`
- the `lpsn_gss_<data>.csv` file is obtained from the download section of [LPSN website](https://lpsn.dsmz.de/login?m) which requires an account and should be updated with each GTDB release 
- warnings should be investigated, but generally indicate challenges situations which are resolved adequately 
8. **u_sel_reps**: select representatives for all named species at NCBI
- `gtdb_species_clusters u_sel_reps ./u_rep_actions/updated_sp_clusters.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv ./u_gtdbtk/gtdbtk_classify.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/ncbi_untrustworthy_sp_assignments.tsv ../ledgers/species_priority.tsv ../ledgers/genus_priority.tsv ../ledgers/ncbi_env_bioprojects.tsv lpsn_gss_2020-11-24.csv u_sel_reps --ani_cache_file ani_cache.tsv -c 96`
- warnings should be investigated, but generally indicate challenges situations which are resolved adequately 
- this method currently hard codes the fact that Shigella species are considered synonyms of E. coli in GTDB starting with the release after R202 (this should probably be moved to a ledger)
9. **u_cluster_named_reps**: cluster genomes to selected GTDB representatives
- `gtdb_species_clusters u_cluster_named_reps ./u_sel_reps/gtdb_named_reps_final.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ./u_sel_reps/gtdb_reps.msh ./u_sel_reps/gtdb_rep_pairwise_ani.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/ncbi_env_bioprojects.tsv u_cluster_named_reps --ani_cache_file ani_cache.tsv -c 96`
- warning regarding ANI neigbhours having an ANI slight >97% (usual threshold for merging) should be monitored (10 cases in R202), but are expected. A "fudge factor" of 0.1% ANI was put in place to stop previous GTDB representatives from being merged when they are extremely close to the 97% boundary in order to account for small changes to genomes and any differences between FastANI versions. If the reported ANI value is >97.1% the situation should be investigated and likely the species should be merged at this point.
- the "Identified N genome pairs meeting ANI radius criteria, but with an AF <0.65" is expected and should be monitored. We will be changing the AF criteria to 0.5 starting in the release after R202. These represent cases where perhaps genomes should be merged into a single species, but ultimately the criteria is a bit arbitrary. So long as this number remains low (<400 in R202; expected to be <100 in next release once AF = 0.5) it isn't critical.
10. **u_cluster_de_novo**: infer de novo species clusters and representatives for remaining genomes
- `gtdb_species_clusters u_cluster_de_novo ./u_cluster_named_reps/gtdb_named_rep_clusters.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ./u_cluster_named_reps/ani_af_rep_vs_nonrep.pkl ../ledgers/gtdb_type_strains.tsv ../ledgers/ncbi_env_bioprojects.tsv u_cluster_de_novo -c 96 --ani_cache_file ani_cache.tsv`
- no warnings are expected
11. **u_cluster_stats**: summary statistics indicating changes to GTDB species cluster membership
- `gtdb_species_clusters u_cluster_stats ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/ncbi_env_bioprojects.tsv u_cluster_stats`
- the logging output should be consulted to verify that the vast majority of genomes in the previous release are assigned to the same species cluster (>99%) and that the vast majority of GTDB species representatives are unchanged (>95%). If these values are low it likely indicates an issue with the workflow until this point or some major change to the set of genomes at NCBI which needs to be investigated. It is critical that genomes do not "bounce" between different species clusters with each GTDB release and the GTDB representatives genomes are largely stable (though, not 100% stable since we will replace representatives when suitably higher quality genomes become available).
12. **u_ncbi_erroneous**: identify genomes with erroneous NCBI species assignments under the GTDB
- `gtdb_species_clusters u_ncbi_erroneous ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/ncbi_untrustworthy_sp_assignments.tsv ../ledgers/ncbi_env_bioprojects.tsv u_ncbi_erroneous`
- no warnings are expected
13. **u_synonyms**: determine synonyms for validly or effectively published species
- `gtdb_species_clusters u_synonyms ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r202_metadata.20201126.tsv ./u_qc_genomes/qc_passed.tsv ./u_ncbi_erroneous/ncbi_misclassified_sp.gtdb_clustering.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ./u_cluster_named_reps/ani_af_rep_vs_nonrep.pkl ../ledgers/gtdb_type_strains.20201029.tsv ../ledgers/species_priority.20201126.tsv ../ledgers/genus_priority.20201103.tsv ../ledgers/ncbi_env_bioprojects.20201105.tsv lpsn_gss_2020-11-24.csv u_synonyms`
- no warnings are expected in general, though `Sphingobium lucknowense` has been an issue for several releases as a result of a complicated and seemingly unresolvable interaction between 3 closely related species clusters
14. **u_curation_trees**: produce curation trees highlighting new NCBI taxa
- `gtdb_species_clusters u_curation_trees ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv ./u_qc_genomes/qc_passed.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/ncbi_env_bioprojects.tsv u_curation_trees --output_prefix gtdb_r202`
- no warnings are expected
15. **u_species_init**: produce initial best guess at names for GTDB species clusters
- `gtdb_species_clusters u_species_init ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv gtdb_r95_genome_paths.tsv gtdb_r202_metadata.tsv gtdb_r202_genome_paths.tsv ./u_qc_genomes/qc_passed.tsv ./u_gtdbtk/gtdbtk_classify.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ./u_synonyms/synonyms.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/species_priority.tsv ../ledgers/genus_priority.tsv ../ledgers/ncbi_env_bioprojects.tsv lpsn_gss_2020-11-24.csv u_species_init`
- frank situation is that this is the most questionable part of the GTDB species cluster workflow as correctly assigning names at this stage is challenging since the curators have not yet establish the final genus names. As such, this step is a best guess at the names which are then further refined in the next step which implements a set of post-curation rules. Curators need the majority of species names to be correctly establish to help with curation, but genus curation needs to be done before final species names can be establish. Very chicken and egg, and the current solution works but is not ideal.
- warnings indicating conflicts between GTDB ledgers and NCBI assignments are expected. As of R202, this was only for the `Clavibacter` species. This should be monitored in so far as to confirm that our ledgers are correct. Masha is the best person to verify such changes warnings are acceptable.
- warnings regarding species name of type strain representative already being in use are acceptable (5 cases in R202)
- other warnings are also acceptable and are provided with the idea that intuition may indicate that something is off, but names will be refined in the next step
16. **u_pmc_species_names**: refine species names using post-manual curation rules
- `gtdb_species_clusters u_pmc_species_names ./u_species_init/gtdb_bac_taxonomy.tsv manual_sp_file.tsv ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv ./u_qc_genomes/qc_passed.tsv ./u_ncbi_erroneous/ncbi_misclassified_sp.gtdb_clustering.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ./u_synonyms/synonyms.tsv ./u_rep_actions/updated_species_reps.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/species_classification.tsv ../ledgers/species_priority.tsv ../ledgers/genus_priority.tsv ../ledgers/specific_epithet_transfer_map_bac.tsv ../ledgers/ncbi_env_bioprojects.tsv lpsn_gss_2020-11-24.csv u_pmc_species_names_bac`
- `gtdb_species_clusters u_pmc_species_names ./u_species_init/gtdb_ar_taxonomy.tsv manual_sp_file.tsv ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv gtdb_r202_metadata.tsv ./u_qc_genomes/qc_passed.tsv ./u_ncbi_erroneous/ncbi_misclassified_sp.gtdb_clustering.tsv assembly_summary_genbank.txt ./u_resolve_types/untrustworthy_type_material.tsv ./u_synonyms/synonyms.tsv ./u_rep_actions/updated_species_reps.tsv ../ledgers/gtdb_type_strains.tsv ../ledgers/species_classification.20201110.tsv ../ledgers/species_priority.tsv ../ledgers/genus_priority.tsv ../ledgers/specific_epithet_transfer_map_ar.tsv ../ledgers/ncbi_env_bioprojects.tsv lpsn_gss_2020-11-24.csv u_pmc_species_names_ar`
- the `manual_sp_file.tsv` is used to indicate names that should be set based on manual curation and is used to resolve any warnings/errors produced by this method (see previous GTDB release to see format of this file)
- all warnings should be understood and deemed acceptable. In particular, all GTDB species clusters must have a unique name.

The new GTDB representative genomes and updated species clustering information should be added to the GTDB after completing the above workflow:
```
metadata_add_representatives_to_database.py ./u_cluster_de_novo/gtdb_clusters_de_novo.tsv <db_name>
```
**(Note by DHP on Dec. 1, 2020)** Pierre, can you please add the `metadata_add_representatives_to_database.py` as a command in the GTDB Migration Tk?

### Manual curation
Manual curation is performed after updating the GTDB species clusters. The following information should be provided to curators by creating a directory in `/srv/projects/gtdb/<release>/<domain>/pre_curation/bac120/<date> which contains the following files:
* trees produced by `u_curation_trees` in the directory `ncbi_new_taxa_trees`
* Bacterial and archaeal [curation trees](https://github.com/Ecogenomics/GTDBNCBI/wiki/Infer-and-decorate-tree-for-new-release) and associated files: `gtdb_<release>_bac120.decorated.tree`, `gtdb_<release>_bac120.decorated.tree-table`, , `gtdb_<release>_bac120.decorated.tree-summary`, , `gtdb_<release>_bac120.decorated.tree-taxonomy`
* Results of `phylorank outliers` in the directory `phylorank_outliers`
* ARB database and filter file: `gtdb_r202_bac120_arb_metadata.txt`, `gtdb_r202_bac120_arb_filter.ift`

Analogous data needs to be put together for Archaea. Inferring the archaea tree typically takes much longer since we use `iqtree` instead of `fasttree`. Trees with alternative marker sets (e.g., rp2) also need to be put together, but these are far less critical than the bac120 and ar122 trees since these are the primary trees used for curation.

### Post-manual curation validation of species clusters
After manual curation, GTDB species names must be finalized and validated by running all the commands beginning with a `pmc` in the order specified in the CLI help menu for the [GTDB Species Cluster Toolkit](https://github.com/Ecogenomics/gtdb-species-clusters). Validation results should be performed in the directory `/srv/projects/gtdb/<gtdb_release>/<domain>/post_curation/<date>` as follows:
1. `gtdb_species_clusters pmc_manual_species taxonomy.pre_curation.tsv gtdb_r202_bac120_scaled_20210408.tree 1_pmc_manual_species`
    * `taxonomy.pre_curation.tsv` is a concatenation of `u_pmc_species_names_ar/final_taxonomy.tsv` and `u_pmc_species_names_bac/final_taxonomy.tsv`
2. `gtdb_species_clusters pmc_replace_generic ./1_pmc_manual_species/manual_species_names.tsv gtdb_r202_bac120_scaled_20210408_tax.tsv 2_pmc_replace_generic`
3. `gtdb_species_clusters pmc_species_names gtdb_r202_bac120_scaled_20210408.tree ./1_pmc_manual_species/manual_species_names.tsv ./2_pmc_replace_generic/taxonomy_updated_sp.tsv pmc_custom_species.tsv gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv ./gtdb_r202_metadata.20201201.with_new_reps.tsv qc_passed.tsv ncbi_misclassified_sp.gtdb_clustering.tsv assembly_summary_genbank.txt untrustworthy_type_material.tsv synonyms.tsv updated_species_reps.tsv ./ledgers/gtdb_type_strains.20201029.tsv ./ledgers/species_classification.20210407.tsv ./ledgers/species_priority.20201126.tsv ./ledgers/genus_priority.20210407.tsv ./ledgers/specific_epithet_transfer_map_bac.tsv ./ledgers/ncbi_env_bioprojects.20201105.tsv lpsn_gss_2020-11-24.csv 3_pmc_species_names`
    * any reported errors should be manually resolved by adding desired species name to `pmc_custom_species.tsv`
    * I have also been manually resolving all `Finalized GTDB species name` warnings by adding cases to `pmc_custom_species.tsv` though this may not be necessary - more investigation is needed
    * `specific_epithet_map.new_cases.tsv` should be sent to curation team (Masha) and results added to the `specific_epithet_transfer_map` ledger
    * the `Species classification ledger` warnings should also be brought to the attention of the curation team (Masha) to see if the species classification ledger for these cases is still valid
    * this step must be repeated with the updated `specific_epithet_transfer_map` ledger and after resolving of any issues identified in steps 4, 5, or 6
    * the taxonomy is `finalized` once this step and steps 4, 5, or 6 pass without any reported errors or all such errors are considered acceptable
4. `gtdb_species_clusters pmc_check_type_species ./3_pmc_species_names/final_taxonomy.tsv gtdb_r202_metadata.20201201.with_new_reps.tsv qc_passed.tsv assembly_summary_genbank.txt untrustworthy_type_material.tsv ./ledgers/gtdb_type_strains.20201029.tsv ./ledgers/species_priority.20201126.tsv ./ledgers/genus_priority.20210407.tsv assembly_summary_genbank.txt lpsn_gss_2020-11-24.csv 4_pmc_check_type_species`
   * `amiguous_sp_priority.tsv` should be empty or any reported cases manually verified
   * TBD: the `species_classification.<date>.tsv` ledger should be considered to remove known cases of incongruence between GTDB and NCBI
   * TBD: the `pmc_custom_species.tsv` should be considered to remove cases that were manually set and thus presumably correct
5. `gtdb_species_clusters pmc_check_type_strains ./3_pmc_species_names/final_taxonomy.tsv gtdb_r202_metadata.20201201.with_new_reps.tsv qc_passed.tsv assembly_summary_genbank.txt untrustworthy_type_material.tsv ./ledgers/gtdb_type_strains.20201029.tsv ./ledgers/ncbi_env_bioprojects.20201105.tsv 5_pmc_check_type_strains`
   * send `type_species_incongruencies.tsv` from previous step and `type_strains_incongruencies.tsv` to curation team (Masha) for manual inspection as ideally these files should be empty
   * TBD: the `species_classification.<date>.tsv` ledger should be considered to remove known cases of incongruence between GTDB and NCBI
   * TBD: the `pmc_custom_species.tsv` should be considered to remove cases that were manually set and thus presumably correct
6. Taxonomy should be verified by running:
    * `gtdb_validation_tk check_file ./3_pmc_species_names/final_taxonomy.tsv --include_species`
    * `gtdb_validation_tk check_generic ./3_pmc_species_names/final_taxonomy.tsv gtdb_r202_metadata.20201201.with_new_reps.tsv ./ledgers/species_classification.20210407.tsv None ./3_pmc_species_names/check_generic`
      * `unsupported_generic_names.tsv` indicates GTDB genera where it is unclear where the genus name originates from; ideally we would be able to account for all GTDB genera; however, perhaps there is too much historical issues (e.g. names changing at NCBI; changing GTDB rules) for this check to be useful
    * `gtdb_validation_tk check_specific ./3_pmc_species_names/final_taxonomy.tsv gtdb_r202_metadata.20201201.with_new_reps.tsv ./ledgers/species_classification.20210407.tsv synonyms.tsv ./3_pmc_species_names/check_specific`
      * `invalid_specific_names.tsv` should be empty or only have a few exceptions due to retired genomes at NCBI, but this is still a work in progress
    * `gtdb_species_clusters pmc_validate ./1_pmc_manual_species/manual_species_names.tsv ./3_pmc_species_names/final_taxonomy.tsv gtdb_r202_bac120_scaled_20210406.tree pmc_custom_species.tsv gtdb_clusters_de_novo.tsv gtdb_r95_metadata.tsv gtdb_r202_metadata.20201201.with_new_reps.tsv qc_passed.tsv ncbi_misclassified_sp.gtdb_clustering.tsv assembly_summary_genbank.txt untrustworthy_type_material.tsv synonyms.tsv updated_species_reps.tsv ./ledgers/gtdb_type_strains.20201029.tsv ./ledgers/species_classification.20210407.tsv ./ledgers/species_priority.20201126.tsv ./ledgers/genus_priority.20210407.tsv ./ledgers/specific_epithet_transfer_map_bac.tsv ./ledgers/ncbi_env_bioprojects.20201105.tsv lpsn_gss_2020-11-24.csv processed_lpsn_data_v3.tsv ground_truth_test_cases.tsv ./6_pmc_validate`
      * this runs a lot of different validation tests; ideally, all tests should past, but in practice there are challenging cases that are exceptions so it is more a matter of manually inspecting cases that fail to establish if they are acceptable and improving the code to better handle identified exceptions for the next releas
      * the `pmc_custom_species.tsv` should be consulted and `ALPHANUMERIC -> ALPHANUMERIC`, `ALPHANUMERIC -> SUFFIXED_LATIN`, `SUFFIXED_LATIN -> ALPHANUMERIC` transitions added to the `pmc_custom_species.tsv` file as a placeholder name should not replace a placeholder. The `SUFFIXED_LATIN -> SUFFIXED_LATIN` are harder to verify as a species may be split up or a genome legitimately reassigned to a different species. Steps 3 to 6 should then be repeated to take these new species names into account.
7. The final taxonomy and curation tree for GTDB representatives is`./3_pmc_species_names/final_taxonomy.tsv` and `./3_pmc_species_names/curation_tree.final_species.tree`. These files should be renamed with an appropriate prefix (e.g., gtdb_r202_bac_) and sent to the curation team. The final GTDB synonyms file is `./3_pmc_species_names/gtdb_synonyms_final.tsv`. These files are uses as the bases for creating the final data files for the GTDB website (Pierre: where have we documented the next steps?)
    * we also need an unscaled tree with the finalized taxonomy which can be obtained by stripping and decorating a tree:
      * `gtdb_validation_tk add_dummy NONE --taxonomy_file final_taxonomy.tsv`
      * `genometreetk strip gtdb_r202_bac120_20210319_unscaled_decorated.tree gtdb_r202_bac120_unscaled.tree`
      * `phylorank decorate gtdb_r202_bac120_unscaled.tree final_taxonomy.dummy_nodes.tsv gtdb_r202_bac120_unscaled_decorated.tree --skip_rd_refine`
      * `gtdb_validation_tk branch_len gtdb_r202_bac120_unscaled_decorated.tree`

### Updating of ledgers to reflect final taxonomy
Any manually modified species names which are reported by the `pmc_manual_species` likely need to be added to an official ledger so these changes can be retained moving forward. The ledger are currently are only mechanism for ensuring a name persists between releases. Otherwise, names are always determined `de novo` based on NCBI assignments as, in general, we want the GTDB to reflect changing taxonomic opinion as reflected by changes at NCBI.

### Suggested improvements to GTDB species workflow
- ideally all ledgers would be tables in the GTDB database and we would provide curators with a web interface to modify these ledgers