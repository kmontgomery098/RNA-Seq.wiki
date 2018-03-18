Reads were aligned to the GRCm38 release 84 version of the M. musculus genome from Ensembl using the HISAT2 (hierarchical indexing for spliced alignment of transcripts) system that currently outperforms TopHat2 in both accuracy and speed. A Burrows-Wheeler transform (BWT) data structure is used as some of the Bowtie2 code is adapted and incorporated into this method. In a human RNA-Seq data set, greater than 35% of reads with a length of 100bp will span multiple exons (Pertea, 2016). For this reason, alignment algorithm composition for RNA-Seq data must contain the ability to account for spliced alignments. The technology utilizes a combination of global Ferragina-Manzini (FM) indices and local FM indexing to efficiently align reads and account for reads that span introns. First, reads are broadly aligned to the global index. When a read doesn’t properly align to a single exon, the local index, spanning 64kb, is used to refine the alignment and correctly extend the read (Kim, 2015). HISAT2 generally yielded alignment speeds less than 1.5 hours per sample, indicating 1 million reads could be aligned in a few minutes. HISAT2 was run with the –x option to include an indexed reference genome using Ensembl gene annotations and the --dta option to tailor results for downstream transcript assembly. 







HISAT2 produced .samfiles that were then converted and sorted within a single step to .bam files using samtools.

 > 
`for file in $DATA/*.sam; do
	BASE=$(basename $file .sam)
	$S/samtools sort -@ 8 -o $BASE.bam $BASE.sam; done`

***
