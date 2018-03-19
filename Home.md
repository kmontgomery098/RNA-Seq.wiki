# Welcome to the RNA-Seq wiki!

This wiki is a condensed version of the differential expression analysis of neuronal cell type-specific translational profiles. The guide is designed to provide reproducible code that can be generally applied to any directory structure.  

## Analysis Steps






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


