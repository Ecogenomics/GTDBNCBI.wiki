### Add surveillance genomes

NCBI holds a growing number of surveillance genomes. We don't analyse them, but we store them to display on the website.

Extract the surveillance genomes from the assembly summary files:

```bash
mkdir -p surveillance_genomes
cd surveillance_genomes

grep -h surveillance \
    ../assembly_summary_bacteria_genbank.txt \
    ../assembly_summary_bacteria_refseq.txt \
    ../assembly_summary_archaea_genbank.txt \
    ../assembly_summary_archaea_refseq.txt \
    > surveillance_genomes_assembly_summary.txt

cut -f1 surveillance_genomes_assembly_summary.txt > surveillance_genomes_list.lst

gtdb_migration_tk add_surveillance_genomes \
    --hostname <hostname> -u <user> -p <password> \
    -d gtdb_release<release#>_temp \
    surveillance_genomes_list.lst
```