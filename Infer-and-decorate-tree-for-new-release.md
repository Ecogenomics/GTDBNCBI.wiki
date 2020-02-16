* The u_species_names method of gtdb_species_clusters creates files listing all archaeal and bacterial reference genome accession numbers. The bacterial tree can be inferred using the GTDB CLI as follows:
  * gtdb -t 96 tree create --genome_batchfile ./u_species_names/bac_genomes.lst --guaranteed_batchfile ./u_species_names/bac_genomes.lst --marker_set_ids 1 --output ./curation_trees/bac --custom_msa_filters --no_gamma --prefix gtdb_r95_bac --individual

* IThe archaeal tree can be inferred using:
  * > gtdb -t 96 tree create --genome_batchfile ./u_species_names/ar_genomes.lst --guaranteed_batchfile ./u_species_names/ar_genomes.lst --marker_set_ids 2 --output ./curation_trees/ar --custom_msa_filters --prot_model WAG --no_support --prefix gtdb_r95_ar --individual
  * > iqtree -nt 96 -s gtdb_r95_ar122_msa.faa -m LG+C10+F+G -ft gtdb_r95_ar122_guide_tree.tree -pre <output_dir>/gtdb_r95_ar122

* Export initial GTDB taxonomy (deprecated: need workflow that uses GTDB-Tk results and initial curation efforts):
  * > gtdb taxonomy gtdb_export --output gtdb_r83_init_taxonomy.20171117.tsv
* Decorate tree with:
    >phylorank decorate gtdb.rooted.tree gtdb_r83_init_taxonomy.20171117.tsv gtdb.decorated.tree

* Calculate PhyloRank plot and scaled tree with:
  * > phylorank outliers gtdb.decorated.tree gtdb_r83_init_taxonomy.20171117.tsv phylorank_decorate --fmeasure_table gtdb.decorated.tree-table --highlight_polyphyly --dpi 300