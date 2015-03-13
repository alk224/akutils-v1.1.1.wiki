
Usage (order is important!!):

chained_workflow-custom_openref.sh input_folder mode

Input folder is usually your current directory.

Mode is either 16S or other.  The difference is if you pass in 16S, chimera checking is performed.

Performs the following scripts from QIIME (in this order):  
**1)** split_libraries_fastq.py  
**2)** pick_otus.py (prefix_suffix picker - set values with akutils_config_utility.sh)  
**3)** pick_otus.py (blast picker followed by cdhit on failures - change similarity threshold in parameter file)  
**4)** pick_rep_set.py  
**5)** parallel_assign_taxonomy_blast.sh  
**6)** make_otu_table.py  
**7)** filter_observation_by_sample.py (removes OTUs with only a single count per sample)  
**8)** normalize_table.py (CSS normalization)  