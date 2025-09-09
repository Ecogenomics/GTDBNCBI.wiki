NCBI is currently updating RefSeq/GenBank on odd numbered months. We are aiming to update the GTDB every year in September. 
Rsync is used to mirror the genome assemblies on NCBI's FTP site. 

### Download Latest NCBI taxonomy
NCBI taxonomy information should be downloaded on the same day that we sync with NCBI.

1. Create the new NCBI taxonomy metadata directory:
2. Download and extract the latest NCBI taxonomy database:
**Both steps should be done for the Prok pipeline, lets create a symlink to the taxdump folder**
```
mkdir -p /srv/db/gtdb_fungal/metadata/release232/ncbi/taxonomy
cd /srv/db/gtdb_fungal/metadata/release232/ncbi/taxonomy
ln -s /srv/db/gtdb/metadata/release232/ncbi/taxonomy/taxdump_<date>/ .
```

### Download the latest RefSeq and GenBank assembly data 
1. In /srv/db/gtdb_fungal/metadata/<release#>/ncbi/taxonomy):
```
rsync ftp.ncbi.nlm.nih.gov::genomes/refseq/fungi/assembly_summary.txt assembly_summary_fungi_refseq.txt      
rsync ftp.ncbi.nlm.nih.gov::genomes/genbank/fungi/assembly_summary.txt assembly_summary_fungi_genbank.txt    
```

2. copy the 2 files and remove the headers
```
cp assembly_summary_fungi_refseq.txt assembly_summary_fungi_refseq_noheaders.txt
cp assembly_summary_fungi_genbank.txt assembly_summary_fungi_genbank_noheaders.txt    
```


remove the 2 first line of each nolargeproject.txt.   
```
sed -i '1,2d' *_noheaders.txt
```

3. For EACH of the assembly summary file downloaded get the 20th column of the file ( this is the ftp URL for each assemblies):
```
export VERSION=232
cut -f20 assembly_summary_fungi_refseq_noheaders.txt | grep 'ftp' > fungal_refseq_r$VERSION.lst
cut -f20 assembly_summary_fungi_genbank_noheaders.txt | grep 'ftp' > fungal_genbank_r$VERSION.lst
```

### Update FTP directory

1. Remove deprecated genomes from FTP directory:
This is the first download of fungal genomes, it has to ben done next cycle

2. Run the rsync command for each of them
```
cd /srv/db/ncbi/new_ftp_structure_fungal/
mkdir r232_logs
cat /srv/db/gtdb_fungal/metadata/release<release_number>/ncbi/taxonomy/fungal_genbank_r<release_number>.lst |parallel --eta -j20 /srv/db/ncbi/new_ftp_structure_fungal/rsync_data.sh '<(' echo {} ')' '&&' echo finished {} '>>' r232_logs/fungal_gbk.log
```


WE ARE HERE


### Copy from NCBI Folder to GTDB Folder

Create the new <release#> folder in `/srv/db/gtdb/genomes/ncbi/`:
```
mkdir -p /srv/db/gtdb/genomes/ncbi/<release#>/refseq/
mkdir -p /srv/db/gtdb/genomes/ncbi/<release#>/genbank/
```

Before copying, list all records in GenBank and RefSeq FTP folders:	
```
gtdb_migration_tk list_genomes -g /srv/db/ncbi/new_ftp_structure/genomes/all/ -o /srv/db/gtdb/metadata/<release#>/ncbi/genome_dirs_ftp.tsv
```

Update RefSeq
```
gtdb_migration_tk update_refseq --cpus 20 --ftp_refseq_directory /srv/db/ncbi/new_ftp_structure/genomes/all/ --new_refseq_directory /srv/db/gtdb/genomes/ncbi/release213/refseq/ --ftp_genome_dirs_file /srv/db/gtdb/metadata/release213/ncbi/genome_dirs_ftp.tsv --old_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release207/refseq/genome_dirs.tsv --arc_assembly_summary /srv/db/gtdb/metadata/release213/ncbi/taxonomy/assembly_summary_archaea_refseq.txt --bac_assembly_summary /srv/db/gtdb/metadata/release213/ncbi/taxonomy/assembly_summary_bacteria_refseq.txt > /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/update_refseq_from_ftp_files.log

```

***

**Optional Step**: Manually curate conflicting genomes.    
Sometimes (rarely), NCBI versioning of assembly is conflicting(GCF_000026325.1_ASM2632v1,GCF_000026325.1_ASM2632v2). The log has to be updated manually.
To track which assembly is conflicting:
```
grep 'to_curate' report_gcf.log
```
Go to the genome directory, clean it ( remove duplicate assembly report, copy the proper version..etc) and updated the status ( unmodified/modified...) in report_gcf.log

***


List all records in the new RefSeq folder
```
gtdb_migration_tk list_genomes -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq -o /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/genome_dirs.tsv
```
Update GenBank folder
```
gtdb_migration_tk update_genbank    
--ftp_genbank_directory /srv/db/ncbi/new_ftp_structure/genomes/all/    
--new_genbank_directory ~/tmp_dir/test_update_refseq_multithreads/    
--new_ftp_genbank_dirs_file /srv/db/gtdb/metadata/release<current_release#>/ncbi/ftp_genome_dirs.tsv    
--old_genbank_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release<old_release#>/genbank/genome_dirs.tsv    
--arc_assembly_summary /srv/db/gtdb/metadata/release<current_release#>/ncbi/taxonomy/assembly_summary_archaea_genbank.txt    
--bac_assembly_summary /srv/db/gtdb/metadata/release<current_release#>/ncbi/taxonomy/assembly_summary_bacteria_genbank.txt    
--cpus 30    
--new_refseq_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release<current_release#>/refseq/genome_dirs.tsv
```
List all records in the new Genbank folder:
```
gtdb_migration_tk list_genomes -g /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/ -o /srv/db/gtdb/genomes/ncbi/release<current_release#>/genbank/genome_dirs.tsv
```

For the next steps of the update, go to [[Update database metadata]]
  
