* The u_species_names method of gtdb_species_clusters creates genomic files pointing to the archaeal and bacterial reference genomes. Marker genes and MSAs are created using GTDB-TK:
  * >gtdbtk identify --cpus 96 --prefix gtdb_r95_ar --batchfile ./u_sp_names/ar_genomes.lst --out_dir ./curation_trees/ar 
  * >gtdbtk align --skip_gtdb_refs --prefix gtdb_r95_ar --cpus 96 --custom_msa_filters --identify_dir ./curation_trees/ar --out_dir ./curation_trees/ar

* Infer new bacterial tree with:
  * > FastTreeMP -wag -nosupport -log gtdb_r95_bac120_fasttree.log < gtdb_r95_bac120_msa.faa > gtdb_r95_bac120.tree

* Infer new archaeal tree with:
  * > FastTreeMP -lg -gamma -nosupport -log gtdb_r95_ar122_fasttree.log < gtdb_r95_ar122_msa.faa > gtdb_r95_ar122_guide_tree.tree
  * > iqtree -nt 96 -s gtdb_r95_ar122_msa.faa -m LG+C10+F+G -ft gtdb_r95_ar122_guide_tree.tree -pre <output_dir>/gtdb_r95_ar122

* Export initial GTDB taxonomy (deprecated: need workflow that uses GTDB-Tk results and initial curation efforts):
  * > gtdb taxonomy gtdb_export --output gtdb_r83_init_taxonomy.20171117.tsv
* Decorate tree with:
    >phylorank decorate gtdb.rooted.tree gtdb_r83_init_taxonomy.20171117.tsv gtdb.decorated.tree

* Calculate PhyloRank plot and scaled tree with:
  * > phylorank outliers gtdb.decorated.tree gtdb_r83_init_taxonomy.20171117.tsv phylorank_decorate --fmeasure_table gtdb.decorated.tree-table --highlight_polyphyly --dpi 300