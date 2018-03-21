Reads were aligned to the GRCm38 release 84 version of the M. musculus genome from Ensembl using the [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml) (hierarchical indexing for spliced alignment of transcripts) system that currently outperforms TopHat2 in both accuracy and speed. HISAT2 was run with the –x option to include an indexed reference genome using Ensembl gene annotations and the --dta option to tailor results for downstream transcript assembly.

In a human RNA-Seq data set, greater than 35% of reads with a length of 100bp will span multiple exons (Pertea, 2016). For this reason, alignment algorithm composition for RNA-Seq data must account for spliced alignments. The technology utilizes a combination of global Ferragina-Manzini (FM) indices and local FM indexing to efficiently align reads and account for reads that span introns. First, reads are broadly aligned to the global index. When a read doesn’t properly align to a single exon, the local index, spanning 64kb, is used to refine the alignment and correctly extend the read (Kim, 2015). 

### Tech Note
HISAT2 generally yielded alignment speeds less than 1.5 hours per sample, indicating 1 million reads could be aligned in a few minutes. The directory structure is very important in order to maintain organization of samples. Additionally, the data can grow exponentially with each step! A master directory holds all of the raw read data in a secondary directories, each named by sample. The outer for loop is to enter each sub-directory (sample by sample). The base name of the indexed genome files (.ht2 file type) is required for option -x, the reference genome path name M_REF.

The sample naming convention is: samplename_S#_L00#_R1_001.fastq.gz
```
export M_REF=/path-to-indexed-genome/genome_tran
export DATA=/path-to-files
for f in /path-to-directories/*/
	do
		cd "$f" && echo Entering into $f || {echo "Error:could not enter into $f";continue;}
		for y in $(ls *.fastq.gz | sed 's/_L00[1234]_R1_001.fastq.gz//g' | sort -u)
		do
			time $HISAT2_HOME/hisat2 -x $M_REF --dta -U $DATA/${f}/${y}_L001_R1_001.fastq.gz,$DATA/${f}/${y}_L002_R1_001.fastq.gz,$DATA/${f}/${y}_L003_R1_001.fastq.gz,$DATA/${f}/${y}_L004_R1_001.fastq.gz -S ./${y}.sam
                done
	done
```

HISAT2 produced .samfiles that were then converted and sorted within a single step to .bam files using samtools.
```
for file in $DATA/*.sam; do
	BASE=$(basename $file .sam)
	$S/samtools sort -@ 8 -o $BASE.bam $BASE.sam; done
```

