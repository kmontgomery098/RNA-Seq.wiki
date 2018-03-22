Filtering out genes that are weakly expressed, and therefore do not have biological significance, improves the power of DE detection (Conesa, 2016). filterCounts of the tweeDEseq package in Bioconductor keeps genes expressed at a level of 0.5 counts per million or greater in at least two. EdgeR employes a filtering method that is less conservative, keeping genes that are expressed a level of 1 cpm (6-7 counts per sample) in two or more libraries. filterCounts provided sufficient filtering of weakly expressed genes for this analysis.
```
library(tweeDEseq)
counts.f<-filterCounts(counts) 
counts.f.conserv<-counts[apply(counts==0,1,sum)<=2,]
```

