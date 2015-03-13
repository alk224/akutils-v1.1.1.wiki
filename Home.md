Welcome to the akutils wiki!

These are scripts I wrote for myself to become more productive in processing MiSeq amplicon data for my dissertation.  I am screening 16S (515F/806R) and ITS2 (primers not yet published).  Maybe some of these scripts will help you.

I added --help and -h functionality to most of these scripts.  Hopefully that helps you to understand what each does.  If not, just look into the script itself.  It is all bash, so hopefully easy enough to understand for the moderately experienced linux user.

My system that everything has been tested on:

Hardware: 2012 MacPro, dual 6-core Intel Xeon E5645 @ 2.4GHz with hyperthreading, 64GB RAM, 3TB internal RAID1, 22TB external hybrid RAID.
OS: Ubuntu Linux 14.04LTS 64bit.
Software: QIIME 1.9.0 and many useful accessories...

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
Uses the awesome utility ITSx (Bengtsson-Palme et al, 2013) to screen demultiplexed data (in fasta format) for sequences containing legitimate ITS reads for your target organisms.  Also requires [HMMer](http://hmmer.janelia.org/) (see [ITSx website](http://microbiology.se/software/itsx/)) for details.

## # QIIME OTU picking workflows:
chained_workflow.sh  
chained_workflow-blast.sh  
chained_workflow-cdhit.sh  
chained_workflow-openref.sh  
chained_workflow-custom_openref.sh  
**[chained_workflow-swarm.sh](https://github.com/alk224/akutils/wiki/chained_workflow-swarm.sh):**

## # QIIME core analyses workflows:
cdiv_for_normalized_tables.sh  
cdiv_for_nonnormalized_tables.sh  
**[mapcats.sh](https://github.com/alk224/akutils/wiki/mapcats.sh):** Lists the category headers for your QIIME-formatted mapping file.  Useful if reviewing categories prior to a cdiv script.

## # Database handling:
db_format.sh  