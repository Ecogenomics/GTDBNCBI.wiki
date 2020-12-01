The `u_cluster_de_novo` method of the [GTDB Species Cluster Toolkit](https://github.com/Ecogenomics/gtdb-species-clusters) creates the files `gtdb_reps_bac.lst` and `gtdb_reps_ar.lst` which list the NCBI accession numbers for all GTDB bacterial and archaeal reference genomes. 

Bacterial reference trees are inferred with FastTree as follows:
  * Bacterial 120 (bac120) marker set:
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_bac.lst --guaranteed_batchfile gtdb_reps_bac.lst --marker_set_ids 1 --output ./reference_trees/bac/bac120_ms/msa --custom_msa_filters --no_tree --individual --prefix gtdb_r202_bac120```
    * Tree inference: ```FastTreeMP -nosupport -wag -log gtdb_r202_bac120_fasttree.log gtdb_r202_bac120_concatenated.faa > gtdb_r202_bac120_fasttree.tree 2> gtdb_r202_bac120_fasttree.out```
    * Non-parametric bootstraps are calculated with the GenomeTreeTk. GTDB R202 required ~? hours and ~30 GB per bac120 bootstrap tree so it is possible to do 25 trees at a time on a ~1 TB machine (e.g. Menzies). Bootstraps *must* be done with the WAG model and *without* the GAMMA model. For GenomeTreeTk v0.1.6 the command is as followed, but be warned older version of GenomeTreeTk are loaded on some machines: ```genometreetk bootstrap gtdb_r202_bac120_fasttree.tree gtdb_r202_bac120_concatenated.faa bootstraps -c 50```

  * Ribosomal protein set 1 (16 bacterial-specific ribosomal proteins; set used by Banfield Lab):
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_bac.lst --marker_set_ids 12 --output ./reference_trees/bac/rp1_ms/msa --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_bac_rp1``` 
    * Tree inference and non-parametric bootstraps are calculated in an analogous manner to the bac120 marker set.

  * Ribosomal protein set 2 (23 universal ribosomal proteins; modified from Rinke et al. 2013):
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_bac.lst --marker_set_ids 11 --output ./reference_trees/bac/rp2_ms/msa --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_bac_rp2``` 
    * Tree inference and non-parametric bootstraps are calculated in an analogous manner to the bac120 marker set.
  

Archaeal reference trees are inferred with IQ-Tree using initial guide trees inferred with FastTree as follows:
  * Archaeal 122 (ar122) marker set:
    * MSA: ```gtdb -t 32 tree create --genome_batchfile gtdb_reps_ar.lst --guaranteed_batchfile gtdb_reps_ar.lst --marker_set_ids 2 --output ./reference_trees/ar/ar122_ms/msa --custom_msa_filters --no_tree --individual --prefix gtdb_r202_ar122```
    * Guide Tree inference: ```FastTreeMP -nosupport -wag -gamma -log gtdb_r202_ar122_fasttree.log gtdb_r202_ar122_concatenated.faa > gtdb_r202_ar122_fasttree.tree 2> gtdb_r202_ar122_fasttree.out```
    * Infer IQ-Tree with [UFBoot and SH-aLRT support values](http://www.iqtree.org/doc/Frequently-Asked-Questions#how-do-i-interpret-ultrafast-bootstrap-ufboot-support-values) : ```iqtree -nt 96 -s gtdb_r202_ar122_concatenated.faa -m LG+C10+F+G -ft gtdb_r202_ar122_fasttree.tree -pre gtdb_r202_ar122_ufboot_shalrt -bb 1000 -alrt 1000 -safe```
    * Non-parametric bootstraps: each IQ-Tree requires ~82 GB of memory which allows 10 tree with 9 CPUs per tree to be inferred at once on a machine with 96 CPUs and 1 TB of memory. Each set of 10 bootstrap trees requires ? hours for GTDB R202. A simple script, `run_iqtree_bootstraps.py`, was used to infer the bootstrap trees. 

  * Archaeal 53 marker set (ar53; modified from Dombrowski et al. 2020):
    * MSA: ```gtdb -t 16 tree create --genome_batchfile  gtdb_reps_ar.lst --guaranteed_batchfile gtdb_reps_ar.lst --marker_set_ids 19 --output ./reference_trees/ar/ar53_ms/msa --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_ar53```
    * Tree inference with support values are computed in an analogous manner to the ar122 marker set.

  * Ribosomal protein set 1 (16 archaeal-specific ribosomal proteins; set used by Banfield Lab):
    * MSA: ```gtdb -t 16 tree create --genome_batchfile  gtdb_reps_ar.lst --marker_set_ids 13 --output ./reference_trees/ar/rp1_ms/msa --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_ar_rp1```
    * Tree inference with support values are computed in an analogous manner to the ar122 marker set.

  * Ribosomal protein set 2 (23 universal ribosomal proteins; modified from Rinke et al. 2013):
    * MSA: ```gtdb -t 16 tree create --genome_batchfile  gtdb_reps_ar.lst --marker_set_ids 11 --output ./reference_trees/ar/rp2_ms/msa --custom_msa_filters --quality_threshold 0 --completeness_threshold 0 --contamination_threshold 100 --cols_per_gene 10000 --min_perc_aa 40 --min_rep_perc_aa 40 --no_tree --individual --prefix gtdb_r202_ar_rp2```
    * Tree inference with support values are computed in an analogous manner to the ar122 marker set.


* Trees can be rooted using:
    > ????

* Dummy leaf nodes used to provide an internal node for species labels useful during manual curation can be added to reference trees using:
    > ????

* The `u_pmc_species_names` method of the [GTDB Species Cluster Toolkit](https://github.com/Ecogenomics/gtdb-species-clusters) produces initial bacterial and archaeal taxonomy files for decorating the reference trees which can be performed with [PhyloRank](https://github.com/dparks1134/PhyloRank) as follows:
    >phylorank decorate gtdb_r202_bac120_fasttree.rooted.tree ./u_pmc_species_names_bac/final_taxonomy.tsv gtdb_r202_bac120_fasttree.decorated.tree

* Calculate PhyloRank plot and scaled tree with:
  * > phylorank outliers gtdb.decorated.tree gtdb_r83_init_taxonomy.20171117.tsv phylorank_decorate --fmeasure_table gtdb.decorated.tree-table --highlight_polyphyly --dpi 300