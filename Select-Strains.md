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
Go to a empty directory and get the genera listings    

`wget http://www.bacterio.net/-ac.html`    
`wget http://www.bacterio.net/-dl.html`    
`wget http://www.bacterio.net/-mr.html`    
`wget http://www.bacterio.net/-sz.html`    

  
<code>
rename 's/-//' ./*
</code>

Get a list of all the pages that contain genus information    
<code>
grep "class='genusspecies'" * | sed -r "s/^.*<a href=['\"]([a-zA-Z0-9]*\.html)['\"]>.*$/http:\/\/www.bacterio.net\/\1/" > genera_sites.list
</code>

Setup some dirs...    
`mkdir genus_html`    
`cd genus_html`    
`mkdir failed`    
`touch failed/failed.list`    


Get scraping...    
<code>
for i in `cat ../genera_sites.list`; do
    wget $i
    if [[ $? -ne 0 ]]; then
        echo $i >> failed/failed.list
    fi
done
</code>

Some html genomes files are not properly formated ( ^M instead of new line )    
`for i in *.html ; do sed -e "s/^M/\n/g" $i > processed_genomes/$i; done`


``DATE=`date +%Y%m%d` ``    
`perl lpsn_parser.pl -d genus_html/ > ${DATE}_parsed_lpsn_scrape.tsv`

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