1. Export the exception list:
    * gtdb -r power tree_exceptions --weighted --output output_file
2. Check manually the output file generated
3. Split the output file in 2 different list (commas delimited): one listing the Bacterial genome id exceptions, one listing Archaeal genome id exceptions.(genome1,genome2,genome_3...)
4. Add those subfiles as exception list in gtdb:
    * gtdb genome_lists create --name 'Bacterial exception list for release 76' -- genomes_ids (list of genomes) --description 'Bacterial exception list for release 76' --set_public
    * gtdb genome_lists create --name 'Bacterial exception list for release 76' -- genomes_ids (list of genomes) --description 'Bacterial exception list for release 76' --set_public
5. Get the Ids of the preivous exception lists
    * gtdb genome_lists view --root
5. Set the previous exception lists to private:
    * gtdb genome_lists edit --list_id (id) --set_private


=========================================================

_How exception creation works:_

There is 2 filters in the exception pipeline:

1. First Filter 
    * Select genomes with Completeness >60 % and Contamination < 15% and Quality_Threshold > 30 % and with an NCBI taxonomy string.
    * For the selected genomes pick genomes where the order rank is not part of order ranks present in the set of genomes passing the normal filter (Completeness >60 & contamination < 10 & QT>60)
2. Second Filter
    * For the Failed genomes, Select the ones with Completeness >80 & Contamination < 10 and QT > 50



