### Generate Ribosomal Metadata:


Identify, extract, and taxonomically classify 16S, 23S, and 5S rRNA genes in genomes against SILVA
  * check if a new version of SILVA has been released (see [[Update Silva]])
  * need to run for 16S, 23S, and 5S rRNA genes

_Current silva version: 138.2_

Example:
```
module load hmmer blast (optional)
gtdb_migration_tk rna_silva -v <current_silva#> -r ssu -g /srv/db/gtdb/genomes/ncbi/release<release#>/genome_dirs.tsv -c 40 -l logs/rna_silva_<current_silva#>_ssu.log --rerun

gtdb_migration_tk rna_silva -g /srv/db/gtdb/genomes/ncbi/release<release#>/genome_dirs.tsv -d /srv/db/gtdb/metadata/release<release#>/representatives/sp_cluster_update/gtdb_r232_domain_report.tsv -v 138.2 -p /srv/db/silva -r ssu -l ./logs/rna_silva_138.2_ssu.log -c 96 
```

Identifies, extracts, and taxonomically classifies 16S rRNA genes in genomes against the Living Tree Project (LTP)
  * check if a new version of [LTP](https://imedea.uib-csic.es/mmg/ltp/#LTP) has been released
  * need to run for 16S

_Current LTP version: 10_2024_\
_Current SSU version: 138.2_

Example:
````
gtdb_migration_tk rna_ltp -g /srv/db/gtdb/genomes/ncbi/release<release#>/genome_dirs.tsv -d /srv/db/gtdb/metadata/release<release#>/representatives/sp_cluster_update/gtdb_r232_domain_report.tsv --ltp_version 10_2024 --silva_version 138.2 -p /srv/db/silva/ltp/ -l ./logs/rna_ltp.log -c 96
````