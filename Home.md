# Welcome to the RNA-Seq Wiki!

This wiki is a condensed version of the differential expression analysis of neuronal cell type-specific translational profiles using RNA-Seq data. The guide is designed to provide reproducible code that can be generally applied to any directory structure for this type of analysis. Additionally, some explanation related to the biological significance of each step is included.   

The following tools are used in this analysis: 
* [Fast QC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml)
* [StringTie](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual)
* [Bioconductor summarizeOverlaps](http://www.bioconductor.org/packages//2.11/bioc/vignettes/GenomicRanges/inst/doc/summarizeOverlaps.pdf)
* [edgeR](https://www.bioconductor.org/packages/devel/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf)
* [GO](http://www.geneontology.org/)
* [GeneMANIA](https://genemania.org/)

## Steps
[Quality Control of Reads](https://github.com/kmontgomery098/RNA-Seq/wiki/Quality-Control)

[Alignment to Reference Genome](https://github.com/kmontgomery098/RNA-Seq/wiki/Alignment)

[Read Counts](https://github.com/kmontgomery098/RNA-Seq/wiki/Read-Counts)

[Gene Filtering](https://github.com/kmontgomery098/RNA-Seq/wiki/Filtering)

[Normalization](https://github.com/kmontgomery098/RNA-Seq/wiki/Normalization)

[Differential Expression](https://github.com/kmontgomery098/RNA-Seq/wiki/Differential-Expression)

[Gene Ontology](https://github.com/kmontgomery098/RNA-Seq/wiki/Gene-Ontology)

[Gene Networks](https://github.com/kmontgomery098/RNA-Seq/wiki/Gene-Networks)

[Citations](https://github.com/kmontgomery098/RNA-Seq/wiki/Citations)


Experimental Design

Covariates: 
* gender
* cell type
* brain region 





Filtering 

Common practice to exclude 0 count data 

DESEQ - limma - voom have better control of false positives 

Normalization

Ballgown object normalizes samples by.... (Pertea, 2016)

EdgeR pseudocounts (CML) only applicable with a single factor

Statistics 

Non-parametric test more appropriate than ANOVA 
3-way sex,celltype,brain region? 


