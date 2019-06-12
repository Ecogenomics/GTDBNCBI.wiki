A number of data files must be created for each GTDB release and placed on the GTDB website at:
https://data.ace.uq.edu.au/public/gtdb/data/releases

# Prerequisites
* GTDB database must be updated to contain latest species clustering information
* GTDB database must be updated to contain the latest GTDB taxonomy
* Data in the updated database should be dumped to a TSV file, e.g.:
> gtdb metadata export --format tab --output gtdb_r89_metadata_20190612.tsv
* The path to the data directory for each genome in the GTDB should be dumped to a TSV file, e.g.:
> gtdb power genome_paths --output gtdb_r89_genome_paths_20190612.tsv

# Updating config.py

The `config.py` file in the [GTDB Release Tk](https://github.com/Ecogenomics/gtdb-release-tk) must be
updated to reflect any changes in the path to data files.

# Generating data files
Functionality for generating website data files is being moved into the [GTDB Release Tk](https://github.com/Ecogenomics/gtdb-release-tk), but currently exists in a number of Python
and SQL scripts. The examples below are all for GTDB r89 and version numbers should be updated
to reflect the current release.

## Taxonomy files
Bacterial and archaeal taxonomy files spanning the species representative genomes can be obtained with:
> gtdb_release_tk taxonomy_files gtdb_r89_metadata_20190612.tsv user_gid_table.tsv 89 .

This creates the `bac120_taxonomy_r89.tsv` and `ar122_taxonomy_r89.tsv` taxonomy files. GTDB user genome IDs are
replaced with a NCBI genome accession where available and a UBA ID otherwise.

## SSU files
Three files spanning different sets of 16S rRNA sequences are placed on the GTDB website:
* bac120_ssu_r89.fna: a single 16S rRNA sequence for each bacterial representative genomes. Only 16S rRNA sequence >1200bp and residing on contigs >5kb are considered. The 16S rRNA sequence with the highest bitscore is selected for each representative genome.
* ar122_ssu_r89.fna: a single 16S rRNA sequence for each bacterial representative genomes. Only 16S rRNA sequence >900bp and residing on contigs >5kb are considered. The 16S rRNA sequence with the highest bitscore is selected for each representative genome.
* ssu_r89.fna: contains all 16S rRNA sequences identified across the set of GTDB genomes passing QC. No 16S rRNA gene length or contig length filtering is applied.