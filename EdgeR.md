(insert introduction)
# Biological Coefficient of Variation

Coefficient of Biological Variation (BCV) is a term introduced with the first publication of the edgeR package (Robinson, 2010). The authors of this software characterized the impact of biological and technical variation on DE gene identification by defining total coefficient of variation as:  

<a href="https://imgbb.com/"><img src="https://image.ibb.co/ivHaHx/Screen_Shot_2018_03_18_at_9_13_14_PM.png"  border="0"></a><br />

Total CV is equivalent to the common dispersion parameter that is explained in the subsequent section. BCV is defined as the unknown variation of genes between replicates. If sequencing depth was infinitely increased, the biological coefficient of variation should not change (McCarthy, 2012). If the BCV is 0.2, the term can also be understood as the true abundance of a gene varying up or down by 20%. In this experiment, BCV is higher than expected given the use of genetically identical mice lines. For example, Chen et al. (2016) found BCV to fall between 0.05 to 0.2 in mice. Overall, a higher BCV indicates higher variability between replicates. 

BCV has a direct effect on power and this effect can be modeled with the RNASeqPower Bioconductor package. This power analysis, coupled with accurate BCV estimates, is pertinent to planning future sequencing experiments. Power is explained in more detail in the results section. 

Multidimensional scaling (MDS), very similar to principal component analysis (PCA), is a method of visualizing complex data in two-dimension (2D). This method of visualization is particularly useful for RNA-Seq data as distances between data points represent log2-fold-changes (FC). Plot distribution can inform of relatedness between samples, as well as relatedness between replicates. Distances correlate to leading BCV between samples.

Correlation is another method of examining reproducibility of biological replicates. ENCODE proposes a spearman correlation greater than 0.9 between isogenic replicates is standard in RNA-Seq experiments (ENCODE, 2016). 
