### Scrape LPSN
```
gtdb_migration_tk lpsn pull_html /srv/db/gtdb/metadata/release<version>/lpsn/
gtdb_migration_tk lpsn parse_html
```

It may be necessary to run `lpsn pull_html` multiple times since downloading of LPSN pages can fail. Failed downloads are indicated in the *_failed.lst files. The `--skip_taxa_per_letter_dl` can be used to speed up additional runs of `pull_html`. There should be no failed downloads before proceeding with `lpsn parse_html`.

### Scrape DSMZ
1. Run the script scripts_dev/dsmz_scrape/dsmz_api_scraper.py test_out to generate 3 files (dsmz_genera,dsmz_species,dsmz_strains):    
```
gtdb_migration_tk bacdive download_strains /srv/db/gtdb/metadata/release<version>/bacdive --username <username> -p <password>
``` 
This script requires a login to connect to the DSMZ API and few special python library (unidecode and requests).


### Create the date table
``` 
gtdb_migration_tk strains date_table 
--lpsn_scraped_species_info /srv/db/gtdb/metadata/release<version>/lpsn/lpsn_species.tsv 
 --lpsn_gss_file lpsn_gss_<date>.csv
--output_file year_table.txt
```

The `lpsn_gss_file` file is obtained from the Download section of the [LPSN website](https://lpsn.dsmz.de/).

### Create a summary table for each source
```
gtdb_migration_tk strains type_table --lpsn_dir ./lpsn/parse_html/ --dsmz_dir /srv/db/gtdb/metadata/release202/dsmz/ --year_table year_table.txt --metadata_file /srv/db/gtdb/metadata/release202/strains_table/metadata_r202_20201028.tsv --ncbi_names /srv/db/gtdb/metadata/release202/ncbi/taxonomy/20200923/names.dmp --ncbi_nodes /srv/db/gtdb/metadata/release202/ncbi/taxonomy/20200923/nodes.dmp --cpus 2 --output_dir . --source_strain all
```

### Add data to database
Key fields in `gtdb_type_strain_summary.tsv` can be added to the database with:
```
metadata_add_to_database.py gtdb_type_strain_summary.tsv ../../../metadata_type_material.desc.tsv --gtdb_version gtdb_pierre_r202
```
**Note: This functionality should be put in the GTDB Migration TK!**

