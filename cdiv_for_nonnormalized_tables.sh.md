
Usage (order is important!!):

cdiv_for_nonnormalized_tables.sh otu_table output_dir mapping_file comma_separated_categories rarefaction_depth processors_to_use tree_file

tree_file is optional.  Analysis will be nonphylogenetic if no tree file is supplied.

For analysis of a normalized table (eg, CSS or DESeq2).  If something fails, try restarting the script and it may complete after skipping the problem step which will give you output so you can inspect your data and troubleshoot later.  Runs a series of scripts on the input normalized table and provides html output.

Performs the following scripts from QIIME (in this order):  
**1)** single_rarefaction.py  
**2)** parallel_beta_diversity.py  
**3)** principal_coordinates.py  
**4)** nmds.py  
**5)** make_emperor.py  
**6)** compare_categories.py (permanova and anosim methods on each category)  
**7)** parallel_multiple_rarefactions.py  
**8)** parallel_alpha_diversity.py  
**9)** make_2D_plots.py  
**10)** collate_alpha.py  
**11)** make_rarefaction_plots.py  
**12)** compare_alpha_diversity.py  
**13)** sort_otu_table.py  
**14)** summarize_taxa.py  
**15)** plot_taxa_summary.py (individual samples and for each category)  
**16)** make_otu_heatmpy.py  
**17)** make_distance_boxplots.py  
**18)** group_significance.py  
**19)** make_emperor.py (biplots)  
**20)** compare_categories.py (tests for effect of read count)  
**21)** supervised_learning.py (each cateogry)  
**22)** plot_rank_abundance.py  

Final output will be in the output folder (subdirectory named for input OTU table within specified output folder).  Look for the file called index.html and double-click so it opens in your browser.  Chrome may be needed for full emperor compatibility.