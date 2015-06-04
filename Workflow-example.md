Once you get comfortable, processing a MiSeq run worth of data is pretty straightforward and doesn't take too much time.  The worst mistakes I have made generally involve not staying organized and misplacing my mapping file.  You want to ensure that your raw data (fastq files) stays preserved and that you can always find a master mapping file which you might keep in spreadsheet format (.ods or .xlsx) so you can export versions to .txt for use in QIIME.  This way if you have to start over, it is never a problem.

**1)** Make a directory to contain your analysis and within that, another directory called "raw_data."

     mkdir my_results_directory
     cd my_results_directory
     mkdir raw_data

**2)** Copy your raw fastq files, a primer file (nondegenerate sequences, fasta format), and a mapping file with barcode sequences in the CORRECT orientation to the raw_data folder.  To check if your barcodes are properly oriented, look at the top of your mapping file (head -5 mappingfile).  Then grep one of the barcode sequences against your index file and pipe the result to word count.

     grep CGGATTCTTGAG index.fq | wc -l  

If you get a large number (thousands), all is good.  If you get zero or a small number (maybe 20), all is not good.  Try another sample or reverse complementing your mapping file sequences (http://arep.med.harvard.edu/labgc/adnan/projects/Utilities/revcomp.html) and rerun the grep command against your index.  If you still can't find a lot of sequences in your data, you might want to consult your sequencing provider.  

**3)** Remove primer sequences.  This can take a long time, so prepare to be patient.  The time to completion depends on the amount of data you have (read length, number of reads) and the degeneracy of your primers (searching for more sequences takes longer).  Run the [strip_primers.sh](https://github.com/alk224/akutils/wiki/strip_primers.sh) script to do this.  Output will be in a directory called "strip_primers_out" and extensions will always be ".fastq".

     strip_primers.sh (rev/comp_primers) (read1) (read2) (index1) (index2)

     strip_primers.sh primerfile.txt read1.fq read2.fq index1.fq index2.fq


**4)** Remove PhiX contamination.  PhiX is more of a problem for single-indexed designs than dual-indexed, but is probably worth removing either way.  Use the [PhiX_filtering_workflow.sh](https://github.com/alk224/akutils/wiki) script.  If you have dual indexes, run the [concatenate_fastqs.sh](https://github.com/alk224/akutils/wiki/concatenate_fastqs.sh) first to combine your indexes.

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

**5)** Join reads.  Not possible or ideal with all runs.  It seems that most 2x150 runs join nicely, but 2x250 and 2x300 runs can be problematic sometimes, and will depend on choice of locus and the resulting amplicon length.  Not to worry, though.  This publication (http://www.ncbi.nlm.nih.gov/pubmed/22170427) suggests you don't lose much information by excluding that reverse read.  Go ahead and join your data and see the outcome.  If you have adequate join success, use the joined data.  If not, just use your index and read 1 from the PhiX filtering step (see next step for details).  However, if you choose to use read 1 only, you should consider redoing the PhiX filtering workflow and not passing in read 2.  This is because read 2 tends to have higher PhiX contamination than read 1 so when you pass in both reads, you will exclude some valid reads from read 1 that were flagged as contaminated by read2, but the PhiX contamination is present only in read 2 which is why such read pairs will fail to join.  Use [Single_indexed_fqjoin_workflow.sh](https://github.com/alk224/akutils/wiki/Single_indexed_fqjoin_workflow.sh) or [Dual_indexed_fqjoin_workflow.sh](https://github.com/alk224/akutils/wiki/Dual_indexed_fqjoin_workflow.sh) to join your data.  Either will produce the desired rd.fq and idx.fq files as output (filenames required for [otu_picking_workflow.sh](https://github.com/alk224/akutils/wiki/otu_picking_workflow.sh)
).

    Single_indexed_fqjoin_workflow.sh (IndexFastq) (Read1Fastq) (Read2Fastq) (IndexLength) (Fastq-join options)

    Dual_indexed_fqjoin_workflow.sh (Index1Fastq) (Index2Fastq) (Read1Fastq) (Read2Fastq) (IndexLength) (Fastq-join options)

Since this example is using concatenated dual indexes, treat them as a single index file.  Navigate back to the raw_data directory.

    Single_indexed_fqjoin_workflow.sh phix_filtered/i1i2.phixfiltered.fq phix_filtered/read1.phixfiltered.fastq phix_filtered/read2.phixfiltered.fastq 16 -m 30 -p 10

**6)** Prep data for processing.  First copy (don't use move unless you are low on disk space) the output from read joining to a processing directory.  Navigate one directory up from the raw data.

    cd ..

    cp ./raw_data/fastq-join_output/idx.fq ./
    cp ./raw_data/fastq-join_output/rd.fq ./

If you opt to use unjoined data, copy your data into the processing directory as "idx.fq" and "rd.fq".  I put another directory in the same place as my raw_data directory that describes the sort of data (eg, 16S or ITS2).  If you are opting to just use read 1, then copy the index and read 1 file from primer stripping to your processing directory, and call the copied files "rd.fq" and "idx.fq."  Move your finalize mapping file to the processing directory, ensuring that the filename begins with "map."  Add a parameter file if you like (filename starting with "parameter", see [otu_picking_workflow.sh](https://github.com/alk224/akutils/wiki/otu_picking_workflow.sh) for more details) to control OTU similarity, open reference parameters, or swarm resolution (all of these can be present without causing conflict in case you prefer to have a master parameter file).  Add a local akutils config file if you need to deviate from your global defaults (run [akutils_config_utility.sh](https://github.com/alk224/akutils/wiki/akutils_config_utility.sh)).

**7)** Once everything is in place, you can run your job.  For instance, for 16S data, use:

    otu_picking_workflow.sh ./ 16S

If you are doing ITS analysis, run the "ITS" mode instead to perform ITSx searches prior to OTU picking (also does chimera filtering if reference is supplied in config file).  If you wish to avoid either chimera filtering or ITSx, run mode "other".  The output from this script should be fully filtered OTU table unless you need to inspect any samples, remove/combine replicates, or discard control samples.  The outputs you are looking for will be in the otu directory named for the workflow that you choose (eg, swarm_otus_d1), and will be called n2_table_hdf5.biom and n2_table_CSS.biom.  There should also be corresponding .summary files.  Inspect these prior to running diversity analysis scripts.  If you are missing the CSS-normalized table, there may have been a minor issue with your output such as low read depth or something.  You may need to generate the normalized data manually from the raw_table.biom.

**8)** If you are satisfied with your table output, you can move to diversity analyses.  I start by making a "core_diversity" folder within my otu-picking output folder.  You should run the [cdiv_for_normalized_tables.sh](https://github.com/alk224/akutils/wiki/cdiv_for_normalized_tables.sh) on the CSS table and [cdiv_for_nonnormalized_tables.sh](https://github.com/alk224/akutils/wiki/cdiv_for_nonnormalized_tables.sh) on the hdf5 table.  The nonnormalized output will yield all metrics (including alpha diversity) based on rarefying your data while the normalized output will yield better beta diversity outputs.  In each case, the output you want will be in your specified output folder, and will be called index.html.  Open this file with Chrome browser to get the full functionality of the emperor 3D ordinations.  If your cdiv scripts break for any reason (crash), try simply restarting using the same command you initially issued.  This should cause the script to skip the broken part and continue to produce the rest of the output so that you can inspect it and maybe figure out why something broke.  Similarly, if you want to rerun a part of it (say add in a factor for beta diversity analysis), delete the folder containing those outputs and rerun the script (make sure to enter the command EXACTLY as before) and that component should be rebuilt automatically and a fresh version of the html output will be generated.  If you ran swarm OTU picking with blast taxonomy assignment at a resolution of 2, have metadata categories "Site" and "Date" and wish to rarefy to 1000 reads you might run (phylogeny.tre is tree file associated with reference database):

    mkdir swarm_otus_d2/OTU_tables_blast_tax/core_diversity

    cdiv_for_nonnormalized_tables.sh swarm_otus_d2/OTU_tables_blast_tax/03_table_hdf5.biom swarm_otus_d2/OTU_tables_blast_tax/core_diversity map.txt Site,Date 1000 12 phylogeny.tre

    cdiv_for_normalized_tables.sh swarm_otus_d2/OTU_tables_blast_tax/03_table_CSS.biom swarm_otus_d2/OTU_tables_blast_tax/core_diversity map.txt Site,Date 1000 12 phylogeny.tre

Output will be available via web browser:

    swarm_otus_d2/OTU_tables_blast_tax/core_diversity/03_table_hdf5/index.html

    swarm_otus_d2/OTU_tables_blast_tax/core_diversity/03_table_CSS/index.html
