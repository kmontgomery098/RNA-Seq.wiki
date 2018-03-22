DE is the most widely used application of RNA-Seq analysis (Conesa, 2016).  Identification of DE genes requires hypothesis testing and robust variability modeling. Statistical models are applied at the gene level, meaning every gene is tested against the null hypothesis. The null hypothesis is defined as equal mean of read counts between two, or more, conditions for every gene (Galaxy, n.d.). In line with the research objectives listed above, hypothesis testing was applied between regions, genders, cell types and treatments. Gene identification was generally ad hoc as Kiss1 neurons in the male AVPV are generally uncharacterized.

EdgeR was utilized for DE analysis. This software was chosen based on a study by Schurch et al.(2016) that found the program to have robust identification of true positives, as well as, consistent control of false discovery rate when fold changes were low with small replicate numbers. The study found statistical power to be acceptable for small replicate numbers, but required a stringent fold-change threshold. Congruent to this study, the following analysis applies a stringent fold-change threshold. EdgeR accurately models heteoskedastic RNA-Seq data by not assuming the variance is the same for each gene. Instead, variance per gene is dependent on a dispersion parameter and actual gene abundance or mean counts. In short, gene expression and biological variation is measured at a per-gene level. The package is well-defined in the user manual and possesses many supporting publications. 

# EdgeR

## Biological Coefficient of Variation

Coefficient of Biological Variation (BCV) is a term introduced with the first publication of the edgeR package (Robinson, 2010). The authors of this software characterized the impact of biological and technical variation on DE gene identification by defining total coefficient of variation as:  

<a href="https://imgbb.com/"><img src="https://image.ibb.co/ivHaHx/Screen_Shot_2018_03_18_at_9_13_14_PM.png"  border="0"></a><br />

Total CV is equivalent to the common dispersion parameter that is explained in the subsequent section. BCV is defined as the unknown variation of genes between replicates. If sequencing depth was infinitely increased, the biological coefficient of variation should not change (McCarthy, 2012). If the BCV is 0.2, the term can also be understood as the true abundance of a gene varying up or down by 20%. In this experiment, BCV is higher than expected given the use of genetically identical mice lines. For example, Chen et al. (2016) found BCV to fall between 0.05 to 0.2 in mice. Overall, a higher BCV indicates higher variability between replicates. 

BCV has a direct effect on power and this effect can be modeled with the RNASeqPower Bioconductor package. This power analysis, coupled with accurate BCV estimates, is pertinent to planning future sequencing experiments. Power is explained in more detail in the results section. 

Multidimensional scaling (MDS), very similar to principal component analysis (PCA), is a method of visualizing complex data in two-dimension (2D). This method of visualization is particularly useful for RNA-Seq data as distances between data points represent log2-fold-changes (FC). Plot distribution can inform of relatedness between samples, as well as relatedness between replicates. Distances correlate to leading BCV between samples.

Complete code available in de_anova-like.Rmd and exploratory.Rmd.

```
#count data read into plotMDS and phenotype information is associated to specific graphics (shape and color)
plotMDS(d_all,pch=points[group],col=colors[group],bg=colors.bg[group],cex=2,method="bcv")
legend("bottomleft",legend=levels(group),pch=points,col=colors,pt.bg=colors.bg,ncol=3)
title(main="Multidimensional Scaling of All Samples in 2D")
```

Correlation is another method of examining reproducibility of biological replicates. ENCODE proposes a spearman correlation greater than 0.9 between isogenic replicates is standard in RNA-Seq experiments (ENCODE, 2016). 

## Generalized Linear Models (GLM)

Negative binomial generalized linear models (GLMs) are applicable to non-normally distributed count data. A log-linear model with explanatory covariates, dispersion and mean, is fit for each gene. Model fit is integrated into the edgeR workflow where statistical tests are applied genewise. Each calculation is repeatedly fit or calculated until convergence. This repeated check for convergence is performed with a unique line search algorithm, improving efficiency and accuracy. Efficiency is further improved by performing these calculations in parallel for each gene (McCarthy, 2012). glmFit will fit the model in R and the dispersion parameter must be specified or it will default to genewise. 

```
#d1 is a DGEList object created in EdgeR
d1<-estimateDisp(d1,design,robust=TRUE) #no effect on downstream analysis but identifies genes that are outliers for mean disperion trend
fit<-glmFit(d1,design)
lrt<-glmLRT(fit,contrast=c(-1,1))
```

## Testing Significance Relative to a Fold-Change Threshold (TREAT)

 A possible next step is to perform likelihood ratio tests; testing coefficients of the linear model in a strategic manner against the null hypothesis that states coefficients are equal to 0. edgeR implements hypothesis testing at the gene level to identify whether gene expression is proportional over various experimental conditions. P-values are adjusted to control the FDR with the Benjamini-Hochberg (BH) method. FDR control is implemented to address multiple comparisons of a large magnitude, upwards of tens of thousands of observations with genetic data. Historically, standard multiple test corrections were not sufficient in distinguishing significant results from false positives in genomic data. This method involves ranking p-values and correcting significance based on the total number of tests. Control of FDR via the BH method is a well-cited adjustment strategy for RNA-Seq data (Benjamini, 1995; McCarthy, 2012).  

 McCarthy et al. (2009) proposes an alternative to testing for genes that deviate from 0 contrasts by performing a modified likelihood ratio test. Testing significance relative to a fold-change threshold (TREAT) is a statistical model to more precisely represent biologically meaningful differential expressions. The test is contained in the edgeR function glmTreat.  While identifying differential expression, arbitrary application of a static threshold for logfold change and p-value inflates the FDR. Rigorous testing on simulated, biological and quality control data provided evidence that this method, TREAT, had the lowest FDR. Additionally, this method identifies the most informative gene ontologies. In this analysis, Log2-FC of 1.1 is set. A value of 1.1 can be interpreted as a 10% FC. The use of this value is based on the rationale that fold changes smaller than 10% are generally not of significant biological interest (McCarthy, 2009). Importantly, this function does not modify FC, only FDR. 

```
reg<-makeContrasts(regionarc-regionavpv,levels=design)
top<-topTags(lrt,n=Inf)
#glmTreat used to focus on biologically meaningful genes 
treat<-glmTreat(fit,con=reg,lfc=log2(1.1))
list<-decideTestsDGE(treat)
summary(decideTestsDGE(treat))
```