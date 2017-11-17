* Infer new tree with:
    >gtdb tree create ...Pierre?...

* Export initial GTDB taxonomy:
    >gtdb taxonomy gtdb_export --output gtdb.decorated.tree gtdb_r<version>_init_taxonomy.<date>.tsv
* Decorate tree with:
    >phylorank decorate ...Pierre?...

* Calculate PhyloRank plot and scaled tree with:
    >phylorank outliers gtdb.decorated.tree gtdb_r<version>_init_taxonomy.<date>.tsv phylorank_decorate --fmeasure_table gtdb.decorated.tree-table --highlight_polyphyly --dpi 300