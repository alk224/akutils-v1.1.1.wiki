Once you get comfortable, processing a MiSeq run worth of data is pretty straightforward and doesn't take too much time.  The worst mistakes I have made generally involve not staying organized and misplacing my mapping file.  You want to ensure that your raw data (fastq files) stays preserved and that you can always find a master mapping file which you might keep in spreadsheet format (.ods or .xlsx) so you can export versions to .txt for use in QIIME.  This way if you have to start over, it is never a problem.  Before you start this process, you need to have run the [akutils_config_utility.sh](https://github.com/alk224/akutils/wiki/akutils_config_utility.sh) script at least once to generate a global config file to tell the scripts where to find important files such as your reference database.  You can also run it in your working directory to generate a local config file to supersede the settings of the global file if you prefer.

**1 - Get organized:** Make a directory to contain your analysis and within that, another directory called "raw_data."

     mkdir my_results_directory
     cd my_results_directory
     mkdir raw_data

**2 - Inspect your raw data:** Copy your raw fastq files, a primer file (nondegenerate sequences, fasta format), and a mapping file with barcode sequences in the CORRECT orientation to the raw_data folder.  To check if your barcodes are properly oriented, look at the top of your mapping file (head -5 mappingfile).  Then grep one of the barcode sequences against your index file and pipe the result to word count.

     grep CGGATTCTTGAG index.fq | wc -l  

If you get a large number (thousands), all is good.  If you get zero or a small number (maybe 20), all is not good.  Try another sample or reverse complementing your mapping file sequences (http://arep.med.harvard.edu/labgc/adnan/projects/Utilities/revcomp.html) and rerun the grep command against your index.  If you still can't find a lot of sequences in your data, you might want to consult your sequencing provider.  

**3 - Remove primer sequences:**  This can take a long time, so prepare to be patient.  The time to completion depends on the amount of data you have (read length, number of reads) and the degeneracy of your primers (searching for more sequences takes longer).  Run the [strip_primers.sh](https://github.com/alk224/akutils/wiki/strip_primers.sh) script to do this (should work on any fastq file).  Output will be in a directory called "strip_primers_out" and extensions will always be ".fastq".

     strip_primers.sh (rev/comp_primers) (read1) (read2) (index1) (index2)

     strip_primers.sh primerfile.txt read1.fq read2.fq index1.fq index2.fq


**4 - Remove PhiX contamination:**  PhiX is more of a problem for single-indexed designs than dual-indexed, but is probably worth removing either way.  Use the [PhiX_filtering_workflow.sh](https://github.com/alk224/akutils/wiki/PhiX_filtering_workflow.sh) script (Specific to MiSeq fastq headers due to the search strings used).  If you have dual indexes, run the [concatenate_fastqs.sh](https://github.com/alk224/akutils/wiki/concatenate_fastqs.sh) first to combine your indexes.

     concatenate_fastqs.sh (fastq1) (fastq2)

I like to cd into the strip_primers_out directory for this and then rename the concatenated index file to something easier to work with.

     cd strip_primers_out

     concatenate_fastqs.sh index1.noprimers.fq index2.noprimers.fq

     mv index1.noprimers_index2.noprimers.fq i1i2.fq

If you haven't already, check that your index sequences as in your index file that you will use contains the sequences found in your mapping file.  Once you are ready, reference the reads with the primers removed as input files

     PhiX_filtering_workflow.sh (output_directory) (mappingfile) (index) (read1) (read2)

     (read2) is optional

I prefer to run this from within the raw_data directory.

     PhiX_filtering_workflow.sh phix_filtered map.txt strip_primers_out/i1i2.fq strip_primers_out/read1.noprimers.fastq strip_primers_out/read2.noprimers.fastq

**5 - Join reads:**  Not possible or ideal with all runs.  It seems that most 2x150 runs join nicely, but 2x250 and 2x300 runs can be problematic sometimes, and will depend on choice of locus and the resulting amplicon length.  Not to worry, though.  This publication (http://www.ncbi.nlm.nih.gov/pubmed/22170427) suggests you don't lose much information by excluding that reverse read, however, a lot has changed since that paper including read lengths (now longer) and quality (now better).  In general, more sequence data will result in more confident taxonomic assignments.  Go ahead and join your data and see the outcome.  If you have adequate join success, use the joined data.  If not, just use your index and read 1 from the PhiX filtering step (see next step for details).  However, if you choose to use read 1 only, you should consider redoing the PhiX filtering workflow and not passing in read 2.  This is because read 2 tends to have higher PhiX contamination than read 1 so when you pass in both reads, you will exclude some valid reads from read 1 that were flagged as contaminated by read2, but the PhiX contamination is present only in read 2 which is why such read pairs will fail to join.  Use [Single_indexed_fqjoin_workflow.sh](https://github.com/alk224/akutils/wiki/Single_indexed_fqjoin_workflow.sh) or [Dual_indexed_fqjoin_workflow.sh](https://github.com/alk224/akutils/wiki/Dual_indexed_fqjoin_workflow.sh) to join your data.  Either will produce the desired rd.fq and idx.fq files as output (filenames required for [otu_picking_workflow.sh](https://github.com/alk224/akutils/wiki/otu_picking_workflow.sh)
).

    Single_indexed_fqjoin_workflow.sh (IndexFastq) (Read1Fastq) (Read2Fastq) (IndexLength) (Fastq-join options)

    Dual_indexed_fqjoin_workflow.sh (Index1Fastq) (Index2Fastq) (Read1Fastq) (Read2Fastq) (IndexLength) (Fastq-join options)

Since this example is using concatenated dual indexes, treat them as a single index file.  Navigate back to the raw_data directory.

    Single_indexed_fqjoin_workflow.sh phix_filtered/i1i2.phixfiltered.fq phix_filtered/read1.phixfiltered.fastq phix_filtered/read2.phixfiltered.fastq 16 -m 30 -p 10

**6 - Prep data for processing:**  First copy (don't use move unless you are low on disk space) the output from read joining to a processing directory.  Navigate one directory up from the raw data.

    cd ..

    cp ./raw_data/fastq-join_output/idx.fq ./
    cp ./raw_data/fastq-join_output/rd.fq ./

If you opt to use unjoined data, copy your data into the processing directory as "idx.fq" and "rd.fq".  I put another directory in the same place as my raw_data directory that describes the sort of data (eg, 16S or ITS2).  If you are opting to just use read 1, then copy the index and read 1 file from primer stripping to your processing directory, and call the copied files "rd.fq" and "idx.fq."  Move your finalized mapping file to the processing directory, ensuring that the filename begins with "map."  Add a parameter file if you like (filename starting with "parameter", see [otu_picking_workflow.sh](https://github.com/alk224/akutils/wiki/otu_picking_workflow.sh) for more details) to control OTU similarity, open reference parameters, or swarm resolution (all of these can be present without causing conflict in case you prefer to have a master parameter file).  Add a local akutils config file if you need to deviate from your global defaults (run [akutils_config_utility.sh](https://github.com/alk224/akutils/wiki/akutils_config_utility.sh)).

**7 - Pick OTUs:** Once everything is in place, you can run your job.  For instance, for 16S data, use:

    otu_picking_workflow.sh ./ 16S

If you are doing ITS analysis, run the "ITS" mode instead to perform ITSx searches prior to OTU picking (also does chimera filtering if reference is supplied in config file).  If you wish to avoid either chimera filtering or ITSx, run mode "other".  The output from this script should be fully filtered OTU tables unless you need to inspect any samples, remove/combine replicates, or discard control samples.  The outputs you are looking for will be in the otu directory named for the workflow that you choose (eg, swarm_otus_d1), and will be called n2_table_hdf5.biom and n2_table_CSS.biom.  There should also be corresponding .summary files.  Inspect these prior to running diversity analysis scripts.  If you are missing the CSS-normalized table, there may have been a minor issue with your output such as low read depth or something.  You may need to generate the normalized data manually from the raw_table.biom. It may not be necessary. but I like to inspect the data at this point, discard the problem samples (remove them from your mapping file), and rerun [otu_picking_workflow.sh](https://github.com/alk224/akutils/wiki/otu_picking_workflow.sh) so that funky reads are not included during de novo clustering (my preference).  This usually means doing the diversity analysis (next step) so you can identify any samples with potential issues and test for problems empirically.  OTU picking in akutils is quite flexible.  See the wiki page for more information on configurability ([otu_picking_workflow.sh](https://github.com/alk224/akutils/wiki/otu_picking_workflow.sh)).

**8 - Make alignment and phylogeny (optional):** If you have data that requires an alignment (not always appropriate or necessary), you may be able to use an existing alignment such as Greengenes, but your analysis will exclude tips not found in the tree so if uncharacterized diversity is important to you, or if you have no reference phylogeny to use and need one, you will need to make your own alignment and phylogeny (for better or worse).  The [align_and_tree_workflow.sh](https://github.com/alk224/akutils/wiki/align_and_tree_workflow.sh) script performs this task for you.  Since all taxonomic assignments within a given OTU-picking directory will use the same representative set of sequences, you can use the same alignment and phylogeny with any of the OTU tables subdirectories contained therein.  This script assumes you are using akutils for your entire analysis so will automatically find your representative sequences for you.  If using the Greengenes 16S alignment make sure you have properly set your alignment template and lanemask files in your akutils config file.  To be sure, run [akutils_config_utility.sh](https://github.com/alk224/akutils/wiki/akutils_config_utility.sh)) with the read function to list settings:

    akutils_config_utility.sh read

To generate an alignment for a single OTU picking directory, run the following:

    align_and_tree_workflow.sh ./swarm_otus_d1 16S

This will create output in ./swarm_otus_d1/pynast_alignment using PyNAST to create the alignment against your supplied template, filtering against your supplied lanemask, and then using fasttree to create a phylogeny (called fasttree_phylogeny.tre).  You will want the final phylogeny for the next step if you wish to use phylogenetic metrics.

If you want to do this for multiple directories, run the following:

    align_and_tree_workflow.sh ALL 16S

This will create output in all OTU-picking subdirectories.  Alternatively, you can use Mafft and filter only the 10% most entropic sites with the following:

    align_and_tree_workflow.sh ./swarm_otus_d1 other

If you are assessing a locus other than 16S, or using a database besides Greengenes, use this option instead.

**9 - Diversity analyses:** If you are satisfied with your table output, you can move to diversity analyses.  The [cdiv_graphs_and_stats_workflow.sh](https://github.com/alk224/akutils/wiki/cdiv_graphs_and_stats_workflow.sh) script is flexible in that it can operate on just one output or on many so you can compare the results of different OTU picking/taxonomy assignment strategies in the context of your own data.  This script should be executed on nonnormalized OTU tables (eg, 03_table_hdf5.biom rather than 03_table_CSS.biom).  It will automatically look for a normalized table accompanying your nonnormalized data and generate output appropriate for that data transformation (beta diversity analyses).  If no normalized table is present, it will only produce output from the nonnormalized data using rarefaction.  Rarefaction depth is automatically determined from the sample with the fewest read counts.  You may need to do more filtering on your table manually, and the QIIME script [filter_samples_from_otu_table.py](http://qiime.org/scripts/filter_samples_from_otu_table.html) is perfect for this.  If you have a sample lingering in your data with just 800 reads and all the rest in excess of 10,000 reads, you might remove it with the following command:

    filter_samples_from_otu_table.py -i 03_table_hdf5.biom -o 03_filtered_table_hdf5.biom -n 10000

It is important to keep the _table_hdf5.biom suffix intact for the purposes of akutils workflows, so keep your naming designations to the front of the file name.  If you want to have an associated normalized table, you should also normalized the filtered table using the QIIME script [normalize_table.py](http://qiime.org/scripts/normalize_table.html):

    normalize_table.py -i 03_filtered_table_hdf5.biom -o 03_filtered_table_CSS.biom

Whether you needed to filter your table or not, run the [cdiv_graphs_and_stats_workflow.sh](https://github.com/alk224/akutils/wiki/cdiv_graphs_and_stats_workflow.sh) script on the "hdf5" table, passing in your mapping file, the categories you want compared, and the number of CPU cores to use:

    cdiv_graphs_and_stats_workflow.sh ./swarm_otus_d1/OTU_tables_blast_tax/03_table_hdf5.biom map.txt Site,Date 12

This will create output in ./swarm_otus_d1/OTU_tables_blast_tax/core_diversity/03_table/index.html

To process the filtered table as above:

    cdiv_graphs_and_stats_workflow.sh ./swarm_otus_d1/OTU_tables_blast_tax/03_filtered_table_hdf5.biom map.txt Site,Date 12

Which will create output in This will create output in ./swarm_otus_d1/OTU_tables_blast_tax/core_diversity/03_filtered_table/index.html

If you don't recall all of your mapping file categories (spelling must be exactly correct!), you can get a quick list of them with the [mapcats.sh](https://github.com/alk224/akutils/wiki/mapcats.sh) command:

    mapcats.sh map.txt

If you have generated multiple OTU picking outputs you wish to compare, you can do so for the same filtering method at the same time.  For instance, you can run:

    cdiv_graphs_and_stats_workflow.sh 03 map.txt Site,Date 12

And the script will find all OTU tables filtered to 0.3% by sample below your working directory and systematically produce outputs for each.  It is looking for the 03 to immediately precede "_table_hdf5.biom" to decide if your output contains valid files according to your supplied prefix.  See the wiki for this script for more information on batch processing of OTU tables ([cdiv_graphs_and_stats_workflow.sh](https://github.com/alk224/akutils/wiki/cdiv_graphs_and_stats_workflow.sh)).

**End of workflow tutorial**

After this it is up to you to process your data further into something that others will find interesting and (hopefully) publishable.  The many wonderful scripts written by the [QIIME](http://qiime.org/scripts/) team will help a lot, but you may also need to play around in R or some statistical package to get the output that really tells your story.  Best of luck to everyone, and I hope you found this tutorial useful.
