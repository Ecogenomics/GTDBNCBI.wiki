# Create GTDB SSU tree
1. gtdb metadata export --format csv --output gtdb_metadata_rXX_<date>.csv
2. gtdb genomes ssu_export --output gtdb_rXX_<date>.fna 
3. genometreetk ssu_tree gtdb_metadata_rXX_<date>.csv gtdb_rXX_<date>.fna . -c 24 --min_scaffold_length 5000
4. genometreetk outgroup ...
5. phylorank decorate ...

Genomes and the scaffold containing the 16S rRNA genes are filtered in order to try and avoid erroneous genes (i.e. 16S rRNA genes that are contamination within the genome). Contaminating 16S rRNA genes are preferentially found in genomes with low estimated quality, poor assembly statistics, and on short scaffolds. A BLAST-based filtering step is also used to filter out 16S rRNA genes that appear to be incongruent with the taxonomic assignment of the genome (see the GTDB manuscript for details).

