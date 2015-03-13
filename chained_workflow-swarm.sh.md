### **chained_workflow-swarm.sh**

Usage (order is important!!):

chained_workflow-swarm.sh input_folder mode

Input folder is usually your current directory.

Mode is either 16S or other.  The difference is if you pass in 16S, chimera checking is performed.

Performs the following scripts from QIIME (in this order):
split_libraries_fastq.py
pick_otus.py (prefix_suffix picker - set values with akutils_config_utility.sh
pick_otus.py (swarm picker)
pick_rep_set.py
parallel_assign_taxonomy_blast.sh
make_otu_table.py
filter_observation_by_sample.py (removes OTUs with only a single count per sample)
normalize_table.py (CSS normalization)