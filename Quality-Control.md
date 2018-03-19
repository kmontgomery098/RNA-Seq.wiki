FastQC was used to assess per base sequence quality, GC content, sequence length distribution, adapter content and sequence duplications. Per base sequence quality is measured by assessing the probability of a sequencing error. Reads are assigned a PHRED score such that good quality reads are assigned scores greater than 28. With a quality score of 30, the probability of an incorrect base call is 1 in 1000(Babraham, 2016). All reads returned median PHRED scores greater than 25 per base. Uniformity of coverage was assumed, as there was no detectable GC bias in the reads. All sequences were of the same 75 bp length. There was no evidence of adapter dimer contamination. 

A few samples were adapter trimmed with BBDuk in order to improve read quality (BBtools). 
```
export DATA=/path-to-files
for file in $DATA/*.fastq.gz; do
	BASE=$(basename $file .fastq.gz)
	$BBT/bbduk.sh in=$DATA/$BASE.fastq.gz out=$DATA/trimmed/$BASE.fastq.gz ref=$BBT/resources/adapters.fa ktrim=r k=23 mink=11 hdist=1; done
```
Sequences from 4 separate lanes were merged in each sample. The average reads per sample were 43 million reads (s.d. 12 million reads). 
