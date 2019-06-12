A number of data files must be created for each GTDB release and placed on the GTDB website at:
https://data.ace.uq.edu.au/public/gtdb/data/releases

# Prerequisites
* GTDB database must be updated to contain latest species clustering information
* GTDB database must be updated to contain the latest GTDB taxonomy
* Data in the updated database should be dumped to a TSV file, e.g.:
> gtdb metadata export --format tab --output gtdb_r89_metadata_20190612.tsv

# Generating data files
Functionality for generating website data files is being moved into the [GTDB Release Tk](https://github.com/Ecogenomics/gtdb-release-tk), but currently exists in a number of Python
and SQL scripts. The examples below are all for GTDB r89 and version numbers should be updated
to reflect the current release.

## Taxonomy files
Bacterial and archaeal taxonomy files spanning the species representative genomes can be obtained with:
> gtdb_release_tk taxonomy_files gtdb_r89_metadata_20190612.tsv user_gid_table.tsv 89 .

This creates the `bac120_taxonomy_r89.tsv` and `ar122_taxonomy_r89.tsv` taxonomy files. GTDB user genome IDs are
replaced with a NCBI genome accession where available and a UBA ID otherwise.