DE is the most widely used application of RNA-Seq analysis (Conesa, 2016).  Identification of DE genes requires hypothesis testing and robust variability modeling. Statistical models are applied at the gene level, meaning every gene is tested against the null hypothesis. The null hypothesis is defined as equal mean of read counts between two, or more, conditions for every gene (Galaxy, n.d.). In line with the research objectives listed above, hypothesis testing was applied between regions, genders, cell types and treatments. Gene identification was generally ad hoc as Kiss1 neurons in the male AVPV are generally uncharacterized.

EdgeR was utilized for DE analysis. This software was chosen based on a study by Schurch et al.(2016) that found the program to have robust identification of true positives, as well as, consistent control of false discovery rate when fold changes were low with small replicate numbers. The study found statistical power to be acceptable for small replicate numbers, but required a stringent fold-change threshold. Congruent to this study, the following analysis applies a stringent fold-change threshold. EdgeR accurately models heteoskedastic RNA-Seq data by not assuming the variance is the same for each gene. Instead, variance per gene is dependent on a dispersion parameter and actual gene abundance or mean counts. In short, gene expression and biological variation is measured at a per-gene level. The package is well-defined in the user manual and possesses many supporting publications. 

# EdgeR

## Biological Coefficient of Variation

Coefficient of Biological Variation (BCV) is a term introduced with the first publication of the edgeR package (Robinson, 2010). The authors of this software characterized the impact of biological and technical variation on DE gene identification by defining total coefficient of variation as:  

<a href="https://imgbb.com/"><img src="https://image.ibb.co/ivHaHx/Screen_Shot_2018_03_18_at_9_13_14_PM.png"  border="0"></a><br />

Total CV is equivalent to the common dispersion parameter that is explained in the subsequent section. BCV is defined as the unknown variation of genes between replicates. If sequencing depth was infinitely increased, the biological coefficient of variation should not change (McCarthy, 2012). If the BCV is 0.2, the term can also be understood as the true abundance of a gene varying up or down by 20%. In this experiment, BCV is higher than expected given the use of genetically identical mice lines. For example, Chen et al. (2016) found BCV to fall between 0.05 to 0.2 in mice. Overall, a higher BCV indicates higher variability between replicates. 

BCV has a direct effect on power and this effect can be modeled with the RNASeqPower Bioconductor package. This power analysis, coupled with accurate BCV estimates, is pertinent to planning future sequencing experiments. Power is explained in more detail in the results section. 

Multidimensional scaling (MDS), very similar to principal component analysis (PCA), is a method of visualizing complex data in two-dimension (2D). This method of visualization is particularly useful for RNA-Seq data as distances between data points represent log2-fold-changes (FC). Plot distribution can inform of relatedness between samples, as well as relatedness between replicates. Distances correlate to leading BCV between samples.

Correlation is another method of examining reproducibility of biological replicates. ENCODE proposes a spearman correlation greater than 0.9 between isogenic replicates is standard in RNA-Seq experiments (ENCODE, 2016). 
