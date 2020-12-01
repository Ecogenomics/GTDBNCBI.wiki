The u_cluster_de_novo method of the [GTDB Species Cluster Toolkit](https://github.com/Ecogenomics/gtdb-species-clusters) creates the files `gtdb_reps_bac.lst` and `gtdb_reps_ar.lst` which list the NCBI accession numbers for all GTDB bacterial and archaeal reference genomes. 

Bacterial reference trees can be inferred as follows:
  * Bacterial 120 (bac120) marker set:
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_bac.lst --guaranteed_batchfile gtdb_reps_bac.lst --marker_set_ids 1 --output ./reference_trees/bac/bac120_ms/msa --custom_msa_filters --no_tree --individual --prefix gtdb_r202_bac120```
    * Tree inference: ```FastTreeMP -nosupport -wag -log gtdb_r202_bac120_fasttree.log gtdb_r202_bac120_concatenated.faa > gtdb_r202_bac120_fasttree.tree 2> gtdb_r202_bac120_fasttree.out```
    * Non-parametric bootstraps are calculated with the GenomeTreeTk. GTDB R95 required ~10 hours and ~15 GB per bac120 tree so it is possible to do 50 trees at a time on a 1 TB machine. Bootstraps *must* be done with the WAG model and *without* the GAMMA model. For GenomeTreeTk v0.0.54 the command is as followed, but be warned older version of GenomeTreeTk are loaded on some machines: ```genometreetk bootstrap gtdb_r202_bac120_fasttree.tree gtdb_r202_bac120_concatenated.faa bootstraps -c 50```

  * Ribosomal protein set 1 (16 bacterial-specific ribosomal proteins; set used by Banfield Lab):
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_bac.lst --marker_set_ids 12 --output ./reference_trees/bac/rp1_ms --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_rp1``` 
    * Tree inference and non-parametric bootstraps are calculated in an analogous manner to the bac120 marker set.

  * Ribosomal protein set 2 (23 universal ribosomal proteins; modified from Rinke et al. 2013):
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_bac.lst --marker_set_ids 11 --output ./reference_trees/bac/rp2_ms --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_rp2``` 
    * Tree inference and non-parametric bootstraps are calculated in an analogous manner to the bac120 marker set.
  

Archaeal reference trees can be inferred as follows:
  * ar122: gtdb -t 96 tree create --genome_batchfile ./u_species_names/ar_genomes.lst --guaranteed_batchfile ./u_species_names/ar_genomes.lst --marker_set_ids 2 --output ./curation_trees/ar --custom_msa_filters --prot_model WAG --no_support --prefix gtdb_r95_ar --individual
  * rp1: gtdb -t 16 tree create --genome_batchfile ./u_species_names/ar_genomes.lst --marker_set_ids 13 --output ./curation_trees/ar/rp1 --custom_msa_filters --cols_per_gene 10000 --no_gamma --prefix gtdb_r95_ar_rp1 --individual --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --min_perc_aa 40 --min_rep_perc_aa 40 --taxa_filter d__Archaea
  * rp2: gtdb -t 16 tree create --genome_batchfile ./u_species_names/ar_genomes.lst --marker_set_ids 11 --output ./curation_trees/ar/rp2 --custom_msa_filters --cols_per_gene 10000 --no_gamma --prefix gtdb_r95_ar_rp2 --individual --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --min_perc_aa 40 --min_rep_perc_aa 40 --taxa_filter d__Archaea
  * Inferring 10 tree with 9 CPUs per tree took 171 hours for GTDB R95 (see run_iqtree_bootstraps.py)
  * repeat IQ-TREE for rp1 and rp2

* Export initial GTDB taxonomy (deprecated: need workflow that uses GTDB-Tk results and initial curation efforts):
  * > gtdb taxonomy gtdb_export --output gtdb_r83_init_taxonomy.20171117.tsv
* Decorate tree with:
    >phylorank decorate gtdb.rooted.tree gtdb_r83_init_taxonomy.20171117.tsv gtdb.decorated.tree

* Calculate PhyloRank plot and scaled tree with:
  * > phylorank outliers gtdb.decorated.tree gtdb_r83_init_taxonomy.20171117.tsv phylorank_decorate --fmeasure_table gtdb.decorated.tree-table --highlight_polyphyly --dpi 300