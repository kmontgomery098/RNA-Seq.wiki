As input, StringTie requires spliced read alignments as sorted .bam files and a reference annotation GTF file to direct assembly. First, transcript expression is quantified per sample. The HISAT2, StringTie and finally Ballgown package, which was not used in this analysis, comprise the new Tuxedo package. 

```
for file in $RNA_ALIGN_DIR/*.bam; do
	BASE=$(basename $file .bam)
	stringtie -p 8 -G $REF_GTF -B -o $BASE/transcripts.gtf -A $BASE/gene_abundances.tsv -l $BASE $RNA_ALIGN_DIR/$BASE.bam; done

```
prepDE.py (available [here](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual) was used to generate count matrices from String Tie output that can be imported into R and used by DESeq2 or EdgeR. 