
Usage (order is important!!):

chained_workflow-custom_openref.sh input_folder mode

Input folder is usually your current directory.

Mode is 16S, ITS, or other.  16S mode employs chimera filtering (usearch61), ITS mode employs ITSx searching, and other mode does neither.

Performs the following scripts from QIIME (in this order):  
**1)** split_libraries_fastq.py  
**2a)** identify_chimeric_seqs.py (16S mode only, uses usearch61 union method)  
**2b)** ITSx_parallel.sh (ITS mode only, not in QIIME)  
**3)** pick_otus.py (prefix_suffix picker - set values with akutils_config_utility.sh)  
**4)** pick_otus.py (blast picker followed by cdhit - open reference - set similarity in parameter file)  
**5)** pick_rep_set.py  
**6)** parallel_assign_taxonomy_blast.sh  
**7)** make_otu_table.py  
**8)** filter_observation_by_sample.py (removes OTUs with only a single count per sample)  
**9)** normalize_table.py (CSS normalization)  