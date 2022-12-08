Pull information from Seqcode, generates a metadata table and push this information to the Database

### Create folder in metadata
```
mkdir metadata/seqcode
cd metadata/seqcode
```

### Pull the data for the website
`gtdb_migration_tk generate_seqcode_table -o . -g /srv/db/gtdb/genomes/ncbi/release214/genome_dirs.tsv`

### Push the metadata_table to GTDB database
