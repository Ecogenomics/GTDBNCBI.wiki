# Syncing Prokaryotic NCBI Genomes

- sync of Archaea done partially by Pierre and partially by Donovan using different scripts; have settled on the method implemented as ncbi_sync in the GTDB Migration Tk which specifically limits requests per second to minimize errors messages from NCBI

- Bacterial RefSeq genomes (assembly_summary_bacteria_refseq_nolargeproject.txt):
  - 526,771 genomes with 148,760 identified as unchanged
  - 58.5 hours using 16 requests per second (--rate 16)
  - 1 failed genomes (GCF_056491165.1 which is now suppressed at NCBI)

- GTDB Migration Tk was modified after the RefSeq genomes were sync'ed to just sync all required genomes for a GTDB release:
  - 1,346,119 total genomes: 199,839 new genomes; 83,285 requiring update
  - 43 hours using 20 requests per second (--rate 20)
  - 1 failed genomes (GCA_056491145.1 which is now suppressed at NCBI)

- Verification of FTP sync:
  - 1,319 genomes passed verification after fix to GTDB Migration Tk to check the uncompressed_checksums.txt file. Unfortunately, the md5checksums.txt file is out-of-date for a small number of *_fcs_report.txt report files, but the correct MD5 sum is in uncompressed_checksums.txt file.

# Syncing Fungal NCBI Genomes

- Sync of fungal genomes:
  - 26,328 genomes with 19,2000 unchanged
  - ~2 hrs with 20 requests per second
  - 230 genomes failed, but these were all HTTP 404 errors and manual spot checking confirmed these are genomes without the required NCBI data files

- Verification of FTP sync:
  - 18 min to verify 26,328 genomes
  - 230 genomes reported as missing a directory as expected