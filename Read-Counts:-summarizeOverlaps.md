summarizeOverlaps runs .bam files in chunks to optimize processing time. Parallel processing at this step was compulsory and the BiocParallel Bioconductor package was utilized with the BPPARAM set to Snowparam. 

```
library("BiocParallel")
register(BPPARAM=SnowParam(2))
```

Although reads are consistently counted one time, this program retains the ability to employ different counting modes. Gapped reads are handled differently with each mode. This analysis utilized “IntersectionNotEmpty” in order to assign reads to a feature when there was complete overlap, even if there was partial overlap of a secondary feature. Output included both gene and transcript count matrices. Transcript matrices were used in comparison against StringTie output and gene matrices were used for downstream differential gene analysis using EdgeR. summarizeOverlaps is run in R and gene/transcript models were stored as R objects for downstream analysis (gmodel and tmodel). Below is an example of how to make a R object with gene counts. Complete code for models in count.Rmd file.   

```
library("Rsamtools")
bamfiles<-BamFileList(filenames,yieldSize = 2000000)
cc<-seqinfo(bamfiles[1])

library("GenomicFeatures")
gtffile<-file.path("/Volumes/Seagate/RNA/kiss/annotate", "Mus_musculus.GRCm38.84.gtf")
txdb<-makeTxDbFromGFF(gtffile,format="gtf",circ_seqs=character())
ebg<-exonsBy(txdb,'gene')
system.time(gmodel<-summarizeOverlaps(features=ebg,reads=bamfiles,
                                      mode="IntersectionNotEmpty",
                                      singleEnd=TRUE,
                                      ignore.strand=TRUE,
                                      BPPARAM=SnowParam()))

save(gmodel,file="gmodel.Rdata")
```


