Once you get comfortable, processing a MiSeq run worth of data is pretty straightforward and doesn't take too much time.  The worst mistakes I have made generally involve not staying organized and misplacing my mapping file.  You want to ensure that your raw data (fastq files) stays preserved and that you can always find a master mapping file which you might keep in spreadsheet format (.ods or .xlsx) so you can export versions to .txt for use in QIIME.  This way if you have to start over, it is never a problem.

**1)** Make a directory to contain your analysis and within that, another directory called "raw_data."  

**2)** Copy your raw fastq files, a primer file (nondegenerate sequences, fasta format), and a mapping file with barcode sequences in the CORRECT orientation to the raw_data folder.  To check if your barcodes are properly oriented, look at the top of your mapping file (head -5 mappingfile).  Then grep one of the barcode sequences against your index file and pipe the result to word count (grep CGGATTCTTGAG index.fq | wc -l).  If you get a large number (thousands), all is good.  If you get zero or a small number (maybe 20), all is not good.  Try another sample or reverse complementing your mapping file sequences (http://arep.med.harvard.edu/labgc/adnan/projects/Utilities/revcomp.html) and rerun the grep command against your index.  If you still can't find a lot of sequences in your data, you might want to consult your sequencing provider.  

**3)** Remove primer sequences.  This can take a long time, so prepare to be patient.  The time to completion depends on the amount of data you have (read length, number of reads) and the degeneracy of your primers (searching for more sequences takes longer).  Run the [strip_primers.sh](https://github.com/alk224/akutils/wiki/strip_primers.sh) script to do this.  

**4)** Remove PhiX contamination.  PhiX is more of a problem for single-indexed designs than dual-indexed, but is probably worth removing either way.  Use the [PhiX_filtering_workflow.sh](https://github.com/alk224/akutils/wiki) script.  

**5)** 
