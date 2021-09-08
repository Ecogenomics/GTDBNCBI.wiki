# Internal GTDB Release Notes

Please add information about any exceptions or other details that occur during the preparation of a release for future reference.

## GTDB R95

- 552 genomes did not have an NCBI Taxonomy at the time of processing genomes for this release. This genomes have not been included in R95 and will be picked up next release.
- NCBI deposited a large number of genome assemblies as part of their Pathogen Surveillance project. These genomes are not included in the GTDB. These genomes are marked as being excluded from RefSeq with the string "derived from surveillance project".

## GTDB R98
- FTP Archaeal finished downloaded on the 29th of Jan 2020
- FTP Bacterial finished downloaded on the 1st of Feb 2020
- NCBI Taxonomy downloaded on the 29th of Jan 2020
- LPSN data downloaded on the 19-Feb-2020 from https://bacterio.net/archive/
- DSMZ data downloaded on the 20-Feb-2020 

## GTDB R200
- Assembly summary files downloaded on the 1st of June 2020
- NCBI Taxonomy downloaded on the 1st of June 2020
- FTP Archaeal finished downloaded on the 1st of June 2020
- FTP Bacterial finished downloaded on the 10th of June 2020

## GTDB R201
- Assembly summary files downloaded on the 6th of August 2020
- Assembly summary files downloaded on the 6th of August 2020
- 447,313 (445,491GB + 1,822RS) genomes are from surveillance project and wont be processed
- 4RS + 13GB without FTP URLs
- FTP Archaeal finished downloaded on the 7th of August 2020
- FTP Bacterial finished downloaded on the 7th of August 2020

## GTDB R202
- Assembly summary files downloaded on the 23th of Sept 2020
- Assembly summary files downloaded on the 23th of Sept 2020
- LPSN data downloaded on the 24th of Sept 2020
- BacDive processed on the 14th of October 2020
- RS_GCF_005860925.2,RS_GCF_005862185.2,RS_GCF_011765685.1 didn not have a ncbi_taxonomy so it has been added manually
    
_**Step timeline**_
- Rsync genomes : ~ 22h with 2 x 75cpus
- Update Refseq genomes: ~ 43h with 1x50cpus
- Update Genbank genomes: ~ 16h with 1x50cpus
- Prodigal : ~10h with 1x75cpus (~25K genomes)
- Hmmsearch TIGR RS : ~14 with 1x30 (7,6K genomes)
- Hmmsearch TIGR GB : ~10h30 with 1x75 (18K genomes)
- Hmmsearch PFAM RS : ~14h with 1x75cpus (8K genomes)
- Hmmsearch PFAM GB : 3days16hrs with 1x75cpus (~85K genomes)

## GTDB R207
- Assembly summary files downloaded on the 19th of July 2021
- Assembly summary files downloaded on the 19th of July 2021
- Remove 631157 from 'large multi-isolate project'
- Running prodigal ( GCA_017853535 seems to have an memory issue but did generate proper file)
- LPSN has been downloaded on the 23rd/24th of August 2021

GCA_019263805.1 do not have NCBI taxonomy, it has to be added manually
```
GCA_905171735.1: NCBI (d__Archaea) and GTDB (d__Bacteria) domains disagree in domain report (Bac = 68.33%; Ar = 13.93%).  
GCA_905171755.1: NCBI (d__Archaea) and GTDB (d__Bacteria) domains disagree in domain report (Bac = 88.33%; Ar = 15.57%).    
GCA_017610335.1: NCBI (d__Bacteria) and GTDB (d__Archaea) domains disagree in domain report (Bac = 17.5%; Ar = 78.69%).    
GCA_016866615.1: NCBI (d__Archaea) and GTDB (d__Bacteria) domains disagree in domain report (Bac = 60.0%; Ar = 11.48%).    
GCA_017610325.1: NCBI (d__Bacteria) and GTDB (d__Archaea) domains disagree in domain report (Bac = 17.5%; Ar = 76.23%).    
GCA_015661575.1: NCBI (d__Bacteria) and GTDB (d__Archaea) domains disagree in domain report (Bac = 27.5%; Ar = 63.93%).    
GCA_905171745.1: NCBI (d__Archaea) and GTDB (d__Bacteria) domains disagree in domain report (Bac = 91.67%; Ar = 17.21%).     
GCA_905171705.1: NCBI (d__Archaea) and GTDB (d__Bacteria) domains disagree in domain report (Bac = 77.5%; Ar = 13.11%).     
GCA_017610485.1: NCBI (d__Bacteria) and GTDB (d__Archaea) domains disagree in domain report (Bac = 16.67%; Ar = 73.77%).    
GCA_017610425.1: NCBI (d__Bacteria) and GTDB (d__Archaea) domains disagree in domain report (Bac = 15.0%; Ar = 65.57%).    
GCA_017610445.1: NCBI (d__Bacteria) and GTDB (d__Archaea) domains disagree in domain report (Bac = 13.33%; Ar = 59.02%).
```

LPT should be migrated to the new LTP data (https://imedea.uib-csic.es/mmg/ltp/) for next iteration
