### **Single_indexed_fqjoin_workflow.sh**

Usage (order is important!!):

Single_indexed_fqjoin_workflow.sh <IndexFastq> <Read1Fastq> <Read2Fastq> <IndexLength> <Fastq-join options>

Example:

Single_indexed_fqjoin_workflow.sh index1.fq read1.fq read2.fq 12 -m 30 -p 30

Will take input reads (read1.fq and read2.fq) and associated index read (index1.fq) and join the reads using fastq-join from ea-utils.  The 12 tells the script your index sequence is 12 bases long, and it will pass -m 30 and -p 30 to fastq-join.

[link to fastq-join script page](https://code.google.com/p/ea-utils/wiki/FastqJoin)

Erik Aronesty (2011). ea-utils : "Command-line tools for processing biological sequencing data"; http://code.google.com/p/ea-utils

