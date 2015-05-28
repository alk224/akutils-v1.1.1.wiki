### **db_format.sh**

Takes a QIIME-formatted reference database (fasta sequences, taxonomy and tree files) plus primer sequences and prunes the database to only include sequence that is specific to your dataset.  Omit the tree file for databases without a resolved phylogeny.

Usage:

db_format.sh <input_fasta> <input_taxonomy> <input_primers> <read_length> <output_directory> <input_phylogeny>

		<input_phylogeny> is optional!!
