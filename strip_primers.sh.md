### **strip_primers.sh**

Usage (order is important!):

strip_primers.sh rev/comp_primers read1 read2 index1 index2

index2 is optional.
   
Resulting files will be output to a subdirectory called fastq-mcf_out.

For some reason (not sure yet), the original version of this script will sometimes produce output with a small proportion of empty fastq records (no sequence where there should be).  I updated the script to produce a subsequent set of files containing "noempties" in the file name, and the script will output how many empty records it removes.


Erik Aronesty (2011). ea-utils : "Command-line tools for processing biological sequencing data"; http://code.google.com/p/ea-utils