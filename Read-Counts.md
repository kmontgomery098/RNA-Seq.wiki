Read counts were generated with two different methods, StringTie and summarizeOverlaps of the Genomic Alignments package in Bioconductor. A M. musculus reference annotation file from Ensembl was incorporated as input to improve quality of counts. Ensembl annotations are the most comprehensive and were chosen in order to obtain a wide-range of gene expression results downstream. 

The two methods had notable differences however, the gene models for summarizeOverlaps were used for downstream DE analysis. 

### Tech Note
Masking ribosomal RNA sequences had no effect on overall count distribution. In any case, the method to achieve this masking involved obscuring rRNA genes during the count step with a grep –wv command on the GTF file. 

# [String Tie](https://github.com/kmontgomery098/RNA-Seq/wiki/Read-Counts:-Stringtie)

# [summarizeOverlaps](https://github.com/kmontgomery098/RNA-Seq/wiki/Read-Counts:-summarizeOverlaps)