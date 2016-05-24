NCBI is currently updating RefSeq/GenBank on odd numbered months. We are aiming to update the GTDB with each release. Rsync is used to mirror the genome assemblies on NCBI's FTP site. 

### Sync with NCBI databases
In `/srv/db/ncbi/from_ftp` sync with RefSeq and GenBank:
```
sync_genbank.sh
rsync_refseq.sh
```

### Copy from NCBI Folder to GTDB Folder

Create the new <release> folder in `/srv/db/gtdb/genomes/ncbi/`:
```
mkdir -p /srv/db/gtdb/genomes/ncbi/release76/refseq/
mkdir -p /srv/db/gtdb/genomes/ncbi/release76/genbank/
```
Create the new <release> folder in `/srv/db/gtdb/metadata/`:
```
mkdir -p /srv/db/gtdb/metadata/release76/ncbi
```
Before copying, list all records in GenBank and RefSeq FTP folders:	
```
scripts_dev/ncbi_genome_dirs.py /srv/db/ncbi/from_ftp/genomes/genbank/ /srv/db/gtdb/metadata/release76/ncbi/ncbi_genbank_genome_dirs.tsv -ftp
scripts_dev/ncbi_genome_dirs.py /srv/db/ncbi/from_ftp/genomes/refseq/ /srv/db/gtdb/metadata/release76/ncbi/ncbi_refseq_genome_dirs.tsv -ftp
```
Update Refseq
```
python update_refseq_from_ftp_files.py 
  --ftp_refseq_directory /srv/db/ncbi/from_ftp/genomes/refseq/
  --new_refseq_directory /srv/db/gtdb/genomes/ncbi/release76/refseq/
  --ftp_genome_dirs_file /srv/db/gtdb/metadata/release76/ncbi_refseq_genome_dirs.tsv
  --old_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release75/refseq/genome_dirs.tsv
```
_Note: This update takes about 24hrs for 62K genomes_

List all records in the new Refseq folder
```
scripts_dev/ncbi_genome_dirs.py /srv/db/gtdb/genomes/ncbi/release76/refseq/ /srv/db/gtdb/genomes/ncbi/release76/refseq/genome_dirs.tsv 
```
Update Genbank folder
```
python update_genbank_from_ftp_files.py
  --ftp_genbank_directory /srv/db/ncbi/from_ftp/genomes/genbank/
  --new_genbank_directory /srv/db/gtdb/genomes/ncbi/release76/genbank/
  --ftp_genbank_genome_dirs_file /srv/db/gtdb/metadata/release76/ncbi/ncbi_genbank_genome_dirs.tsv
  --old_genbank_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release75/genbank/genome_dirs.tsv
  --new_refseq_genome_dirs_file /srv/db/gtdb/genomes/ncbi/release76/refseq/genome_dirs.tsv
```

For the next steps of the update, go to * [[Update database metadata]]

we need to run the checkm and  metadata
     Once the metadata are generated:
     	> python update_database.py 
     		--checkm_profile_new_genomes path/to/checkm.profiles.tsv 
     		--genome_dirs_file /srv/db/gtdb/genomes/ncbi/2016_02_26/genbank/genome_dirs.tsv 
     		--ftp_download_date 2016-01-23 
     		--database genbank
     

		

*_How update_refseq_from_ftp.py works:_

_- for each domain:_
		_- we list the Refseq records present in the FTP folder (they have to be qualified as latest)_
		_- we list the Refseq records present in the previous GTDB folder_
		_- if a genome is present in the FTP list but not in the old GTDB list:_
			_We add the genome folder to the new gtdb folder_
			_TODO: Check if the new genome is actually a new version of an existing genome and replace the old one by this new one_
		_- if a genome is not present in the FTP _
			_We delete the genome from GTDB_
			_We modify the lists having the deleted genomes._
		_if the genomes is present in both FTP and old GTDB:_
			_We compare the checksum file of the 2 folder_
			_If the checksum of the genomic.fna.gz and/or protein.faa.gz files are different:_
				_-We copy the FTP folder to the new GTDB folder_
				_-We unzip all gz file in the new GTDB folder_
				_-We update the sha sizes in the GTDB _
			_If checksum of the genomic.fna.gz and/or protein.faa.gz files are the same:_
				_-We copy the old GTDB folder to the new GTDB folder_
				_-We compare the genbank files between the GTDB folder and FTP folder:_
				_If there is a change:_
					_We copy the genbank files from FTP that are different from the GTDB folder_
					_We copy the checksum files from FTP_
				_-We compare the report files between the GTDB folder and FTP folder:_
				_If there is a change:_
					_We copy the report files from FTP that are different from the GTDB folder_
					
How update_database.py works:
There is 3 files listing the records:
        dict_existing_records = that get all records present in GTDB
        list_checkm_records = that get all records present in the new Checkm File ( All new genomes)
        genome_dirs_dict = that get all records present in the latest GTDB folder ( from genome_dirs.tsv)

Here are the cases:
    1-new genomes:
        -present in list_checkm_records but not in dict_existing_records
        - all info(genomes,path,sha256....) are inserted
    2- new version of the genomes:
        -present in list_checkm_records and previous version in dict_existing_records
        - all info are updated ( Do we want to track this to warn users having those genomes in some lists? )
    3- existing genomes present in list_checkm_records:
       - this means that the protein.faa file has changed
       - all info are updated
    4-missing genomes:
        -present in dict_existing_records  but not in genome_dirs_dict
        -we track this to warn users having those genomes in some lists
        -all info are removed
    5- existing genomes not present in list_checkm_records:
        -This is a bit trickier.
        - Those genomes are not new and do not have new pretein.faa file.
        -But it can happen that they have been moved to another specie/genus or even higher ( maybe).
        -So the path need to be check to see if this is the same folder. If so file_path is updated
        -Basically this test need to be done to all records that are not part of the 4 first tests.
        
        

			