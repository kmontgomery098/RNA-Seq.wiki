Despite steps during RNA extraction or experimental design to quality control data, RNA-Seq can produce counts that are highly variable both within and between samples. Technical variation must be corrected in order to proceed with DE testing. Different standard RNA-Seq normalization methods were tested and validated for this specific data set. A rather basic normalization method involves normalizing counts by total reads or library size (Figure 4b). This would stabilize any variation in sequencing depth. Although this is still widely applied, this method does not correct for qualities of RNA-Seq data known to increase variability between counts such as gene length. Generally, within sample normalization corrects effects of feature length, feature type and overall library size or depth (Conesa, 2016). RPKM (reads per kilo base of exon model per million mapped reads) normalization is typically superior to library size normalization for within sample variation (Figure 4c.). RPKM normalization is meant to produce an adjusted read count per 1,000 bases that accounts for a large library size, often many millions of reads. RPKM is not applicable to between sample normalization.

<a href="https://imgbb.com/"><img src="https://image.ibb.co/kSFWPc/Screen_Shot_2018_03_18_at_9_04_47_PM.png"  border="0"></a>

Although Ballgown is proposed as a package to use in tandem with StringTie in Pertea et al., RPKM and upper quartile normalization implemented in the Stringtie-Ballgown workflow was not applicable to this data distribution. This normalization scheme was not sufficient and extreme distribution differences between samples persisted (Appendix Va.). Instead, a python script available from the StringTie website called prepDE.py was used to extract raw read counts and transcript data was manually normalized with edgeR to complete downstream analysis. Additionally, edgeR was used for downstream analysis of summarizeOverlaps output.

Conditional quantile normalization (CQN) and trimmed mean of m-values (TMM) normalization were two between sample normalization methods assessed for this data set (below). tweeDESeq had designed a normalizeCounts function which integrated these two methods. Visual confirmation with MA-plots and hypothesis testing was applied in order to identify which normalization method was uniformly accurate. A MA-plot represents log fold change and log concentration between two conditions on each axis (Appendix Vb.). CQN accounts for GC content and feature length therefore, an annotation file with GC content per gene was required input for this function. TMM adjusts library size to be approximately equal by applying a normalization factor to each sample. As a result, an effective library size adjusts all count values and is used to calculate dispersion.  

All sample distributions were repeatedly tested under the following assumption to confirm accuracy between sample normalization: 
	
A small portion of genes are expressed in any given cell type. Therefore, most genes should not be differentially expressed. If most genes are not differentially expressed, log ratios should be centered at 0 (below).

<a href="https://ibb.co/n2OiaH"><img src="https://preview.ibb.co/cPfUFH/Screen_Shot_2018_03_21_at_10_52_16_PM.png" alt="Screen_Shot_2018_03_21_at_10_52_16_PM" border="0"></a> 

Hypothesis testing to check normalization procedure of 4 Female AVPV samples, 2 biological replicates for both the input (I), whole heterogeneous tissue transcripts and immunoprecipitates (IP), Kiss1 neuron transcripts . a. displays the distribution of read counts unnormalized. b. displays normalized read count by total number or reads or library size. c. displays RPKM normalization that integrates feature lengths and library size as normalization factors. d. displays the TMM normalization method, the only method to perform as expected. TMM properly centers counts at 0. e displays CQN normalization that integrates GC content and feature length. This normalization did also not properly center counts at 0.

TMM normalization is integrated into the edgeR workflow with calcNormFactors.

```
d<-calcNormFactors(d,method="TMM")
#d is a DGEList object
```

<a href="https://ibb.co/cEJVpc"><img src="https://preview.ibb.co/g6nO9c/Screen_Shot_2018_03_21_at_11_02_26_PM.png" alt="Screen_Shot_2018_03_21_at_11_02_26_PM" border="0"></a>

Count Distribution with Log2 Transformed TMM Normalization. All sample distributions are approximately even. This figure is only for visualization purposes as all TMM normalization was performed per DE analysis. Counts are filtered with filterCounts and then applied to a formal edgeR DGEList. TMM normalization is integrated into the edgeR workflow. MA plots are another technique  to visually confirm normalization. 
