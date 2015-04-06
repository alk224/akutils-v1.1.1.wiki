Welcome to the akutils wiki!

These are scripts I wrote for myself to become more productive in processing MiSeq amplicon data for my dissertation.  I am screening 16S (515F/806R) and ITS2 (primers not yet published).  Maybe some of these scripts will help you.

I added --help and -h functionality to most of these scripts.  Hopefully that helps you to understand what each does.  If not, just look into the script itself.  It is all bash, so hopefully easy enough to understand for the moderately experienced linux user.

My system that everything has been tested on:

Hardware: 2012 MacPro, dual 6-core Intel Xeon E5645 @ 2.4GHz with hyperthreading, 64GB RAM, 3TB internal RAID1, 22TB external hybrid RAID.
OS: Ubuntu Linux 14.04LTS 64bit.
Software: QIIME 1.9.0 and many useful accessories...

I also try to test most scripts on the monsoon compute cluster at NAU which runs Centos 6.6.

If your system is terribly different from mine (OS mainly), these scripts might not work very well for you.  If they do work, it is probably worthwhile to do a fresh git pull command about once a week as I am regularly tweaking these scripts to be more efficient, provide more meaningful output, and to stay functional as various dependencies change.

***

## # Script descriptions:

**[akutils_config_utility.sh](https://github.com/alk224/akutils/wiki/Home/akutils_config_utility.sh):** This is the backend for several of these scripts.  Before you do anything, run this script to get all of your references and global settings properly set up.  Some of the references that you set in this utility still don't function, but will probably change at some point.

## # Fastq file handling:
**[concatenate_fastqs.sh](https://github.com/alk224/akutils/wiki/concatenate_fastqs.sh):** For two fastq files in phase (reads in the same order), combines the sequences and quality scores, file 1 in front of file 2.  Useful if you want to demultiplex as with single indexes, but you have two index reads.  
**[Single_indexed_fqjoin_workflow.sh](https://github.com/alk224/akutils/wiki/Single_indexed_fqjoin_workflow.sh):** Using the excellent utility fastq-join from ea-utils, joins paired end Illumina data with a separate single indexing read.  Output will be two files, rd.fq and idx.fq.  
**[Dual_indexed_fqjoin_workflow.sh](https://github.com/alk224/akutils/wiki/Dual_indexed_fqjoin_workflow.sh):** Same as above, but in case you have two index reads.  Output is still rd.fq and idx.fq.  
**[strip_primers.sh](https://github.com/alk224/akutils/wiki/strip_primers.sh):** Using ea-utils functions and taking raw fastq files, a list of primer sequences (rev/comp orientation), and a QIIME-formatted mapping file as input (indexes correctly oriented), removes primers or adapters from your sequence files.  
**strip_primers_parallel.sh:** -- does not work correctly.  I will remove soon -- Parallel implementation of strip_primers.sh, but is not leaving the read files in phase with the index file.  Still useful for genomic data sets if the samples are already demultiplexed.  
**primers.16S.ITS.fa:** List of 16S and ITS2 primers in nondegenerate, fasta format for use with sequencing runs generated at NAU EnGGen facility.  Pass this in to strip_primers.sh.  
**[PhiX_filtering_workflow.sh](https://github.com/alk224/akutils/wiki/Home/PhiX_filtering_workflow.sh):**
Uses Smalt to filter contaminating PhiX reads from Illumina data.

## # ITS sequence analysis:
**[ITSx_parallel.sh](https://github.com/alk224/akutils/wiki/ITSx_parallel.sh):**
Uses the awesome utility ITSx (Bengtsson-Palme et al, 2013) to screen demultiplexed data (in fasta format) for sequences containing legitimate ITS reads for your target organisms.  Also requires [HMMer](http://hmmer.janelia.org/) (see [ITSx website](http://microbiology.se/software/itsx/) for details).

## # QIIME OTU picking workflows:

All OTU picking workflows take input read files (must be named rd.fq and idx.fq) and some mapping file (must start with map) and processes the data all the way to filtered and normalized OTU tables.  Includes a preprocessing step using the prefix_suffix picker in QIIME to first collapse (dereplicate) data.  You might want to use a longer prefix length if your data is very high quality, or a shorter length if you have lower quality data.  I typically leave the suffix length set to 0.  All workflows will attempt to pick up where they left off if something breaks.  If something does break, it is a good idea to delete the folder containing output from the last step attempted (see log file) and then reissue the same command.  This saves time and also makes all the workflows compatible so if you want to compare BLAST output to CD-HIT, you can execute the commands in the same folder and the workflow you run second will utilize the same output from the preceding steps which saves both time and disk space.  All of these workflows use BLAST for taxonomy assignment which I know is slower, but it also seems to be far more accurate than the other assigners I have tried.  Use as many cores as you can for taxonomy assignment to speed up this rate-limiting step.  All workflows will also look for a parameter file in your directory so you can modify the OTU picking step.

**Workflow steps:**  
**1)** split_libraries_fastq.py  
**2a)** identify_chimeric_seqs.py (16S mode only, uses usearch61 union method)  
**2b)** ITSx_parallel.sh (ITS mode only, not in QIIME)  
**3)** pick_otus.py (dereplication by prefix_suffix)  
**4)** pick_otus.py (method according to workflow)  
**5)** parallel_assign_taxonomy_blast.py  
**6)** make_otu_table.py  
**7)** filter_observations_by_sample.py (not in QIIME, get it here: https://gist.github.com/adamrp/7591573)  
**8)** normalize_table.py (CSS mode)  
 
**[chained_workflow-blast.sh](https://github.com/alk224/akutils/wiki/chained_workflow-blast.sh):** Uses BLAST as the main OTU picker (closed reference).  Adjust similarity threshold in your parameter file.  
**[chained_workflow-cdhit.sh](https://github.com/alk224/akutils/wiki/chained_workflow-cdhit.sh):** Uses CD-HIT as the main OTU picker (de novo).  Adjust similarity threshold in your parameter file.  
**[chained_workflow-openref.sh](https://github.com/alk224/akutils/wiki/chained_workflow-openref.sh):** Uses the pick_open_reference_otus.py script as the main OTU picker (open reference, UCLUST).  Adjust similarity threshold, and any other UCLUST-specific options in your parameter file.  
**[chained_workflow-custom_openref.sh](https://github.com/alk224/akutils/wiki/chained_workflow-custom_openref.sh):** Uses BLAST for the closed reference step and CD-HIT for the de novo step (open reference).  Adjust similarity threshold in your parameter file.  
**[chained_workflow-swarm.sh](https://github.com/alk224/akutils/wiki/chained_workflow-swarm.sh):** Main OTU picking with Swarm (de novo).  Adjust swarm resolution in your parameter file.  

## # QIIME core analyses workflows:
**[cdiv_for_normalized_tables.sh](https://github.com/alk224/akutils/wiki/cdiv_for_normalized_tables.sh):** Runs a series of analysis scripts against your normalized (eg, CSS) OTU table and provides html output.  Does not yield alpha diversity output (use nonnormalized workflow).  
**[cdiv_for_nonnormalized_tables.sh](https://github.com/alk224/akutils/wiki/cdiv_for_nonnormalized_tables.sh):** Runs a series of scripts on your OTU table and provides html output.  Utilizes rarefaction for various comparisons and produces alpha diversity output.  
**[mapcats.sh](https://github.com/alk224/akutils/wiki/mapcats.sh):** Lists the category headers for your QIIME-formatted mapping file.  Useful if reviewing categories prior to a cdiv script.

## # Database handling:
**db_format.sh:** This is meant to help you to generate a locus-specific database from a database of full-length sequences (eg, extracting V4 reads from Greengenes), which can save time and improve taxonomic accuracy.  Unfortunately this script is not yet finished, but should be functional by summer at latest.  It requires a functional PrimerProspector to be installed which is an issue because the version that comes with the QIIME 1.9 requires a different version of python that QIIME.  There is a remedy for this, but it also is not quite ready.  Stay tuned and consider reading Werner et al (2012) for a refresher on why this is good practice (Werner, J. J., Koren, O., Hugenholtz, P., DeSantis, T. Z., Walters, W. a, Caporaso, J. G., … Ley, R. E. (2012). Impact of training sets on classification of high-throughput bacterial 16s rRNA gene surveys. The ISME Journal, 6(1), 94–103).