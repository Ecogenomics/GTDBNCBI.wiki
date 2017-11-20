* Infer new tree with:
    >gtdb -t 40 tree create --ncbi_dereplicated --donovan_sra_dereplicated --marker_set_ids 1 --taxa_filter d__Bacteria --output bac120.< release >.< date >  
    >gtdb -t 40 tree create --ncbi_dereplicated --donovan_sra_dereplicated --marker_set_ids 2 --taxa_filter d__Archaea --output ar122.< release >.< date >

* Export initial GTDB taxonomy:
    >gtdb taxonomy gtdb_export --output gtdb_r83_init_taxonomy.20171117.tsv
* Decorate tree with:
    >phylorank decorate gtdb.rooted.tree gtdb_r83_init_taxonomy.20171117.tsv gtdb.decorated.tree

* Calculate PhyloRank plot and scaled tree with:
    >phylorank outliers gtdb.decorated.tree gtdb_r83_init_taxonomy.20171117.tsv phylorank_decorate --fmeasure_table gtdb.decorated.tree-table --highlight_polyphyly --dpi 300