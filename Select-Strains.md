### Scrape LPSN
```
gtdb_migration_tk lpsn pull_html /srv/db/gtdb/metadata/release<version>/lpsn/
gtdb_migration_tk lpsn parse_html
```

### Scrape DSMZ
1. Run the script scripts_dev/dsmz_scrape/dsmz_api_scraper.py test_out to generate 3 files (dsmz_genera,dsmz_species,dsmz_strains):    
```
gtdb_migration_tk bacdive download_strains /srv/db/gtdb/metadata/release<version>/bacdive --username <username> -p <password>
``` 
This script requires a login to connect to the DSMZ API and few special python library (unidecode and requests).

### Scrape Straininfo
Straininfo is now unavailable 
Currently, we are still using the info from previous version.Copy the straininfo folder from previous version.



### Create the date table
``` 
gtdb_release_tk strains date_table 
--lpsn_species_info /srv/db/gtdb/metadata/release95/lpsn/lpsn_species.tsv 
--dsmz_species_info bacdive/dsmz_species.tsv 
--straininfo_species_info /srv/db/gtdb/metadata/release95/straininfo/20181119/straininfo_strains.tsv 
--output_file year_table.txt
```

### Create a summary table for each source
```
gtdb_release_tk strains type_table --lpsn_dir lpsn/ --dsmz_dir bacdive/ --straininfo_dir straininfos/ 
--year_table year_table.txt 
--metadata_file ~/gtdbtk/release89/data_for_ms/benchmark/genomes/10K_UBAs/compare_taxonomy/gtdb_metadata_r89.tsv --ncbi_names /srv/db/gtdb/metadata/release95/ncbi/taxonomy/download_from_desktop/names.dmp --ncbi_nodes /srv/db/gtdb/metadata/release95/ncbi/taxonomy/download_from_desktop/nodes.dmp --cpus 2 --output_dir . --source_strain all

