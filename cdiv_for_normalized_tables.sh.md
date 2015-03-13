
Usage (order is important!!):

cdiv_for_normalized_tables.sh otu_table output_dir mapping_file comma_separated_categories rarefaction_depth processors_to_use tree_file

tree_file is optional.  Analysis will be nonphylogenetic if no tree file is supplied.

For analysis of a normalized table (eg, CSS or DESeq2).  If something fails, try restarting the script and it may complete after skipping the problem step which will give you output so you can inspect your data and troubleshoot later.  Runs a series of scripts on the input normalized table and provides html output.

Performs the following scripts from QIIME (in this order):  
**1)** parallel_beta_diversity.py  
**2)** principal_coordinates.py  
**3)** nmds.py  
**4)** make_emperor.py  
**5)** compare_categories.py (permanova and anosim methods on each category)  
**6)** make_2D_plots.py  
**7)** sort_otu_table.py  
**8)** summarize_taxa.py  
**9)** plot_taxa_summary.py (individual samples and for each category)  
**10)** make_otu_heatmpy.py  
**11)** make_distance_boxplots.py  
**12)** group_significance.py  
**13)** make_emperor.py (biplots)  
**14)** compare_categories.py (tests for effect of read count)  
**15)** supervised_learning.py (each cateogry)  
**16)** plot_rank_abundance.py  

Final output will be in the output folder (subdirectory named for input OTU table within specified output folder).  Look for the file called index.html and double-click so it opens in your browser.  Chrome may be needed for full emperor compatibility.