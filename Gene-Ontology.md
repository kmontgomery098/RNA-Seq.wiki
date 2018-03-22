The amount of information contained in a DE analysis is often incomprehensible; it is possible to identify thousands of up or down-regulated genes in varying experimental conditions. To address characterization of highly complex gene expression patterns, a large repository of gene ontology (GO) search terms was compiled. The GO consortium groups genes by molecular function, cellular component or biological processes. Additionally, descriptive terms or phrases are matched that characterize functionality. With any given DE gene set, running only gene names, GO analysis can reveal highly expressed processes and the number of genes associated with that term. 

Entrez gene IDs are required for GO analysis and can be obtained for M. musculus from the org.Mm.eg.db Bioconductor library. 

```
#Add annotations
#get entrez ids that are mapped to ensembl id
entrez_id<-org.Mm.egENSEMBL2EG
mapped_entrez<-mappedkeys(entrez_id)
ensemblentrez_list<-as.list(entrez_id[mapped_entrez])
m<-match(d1$genes$genes,names(ensemblentrez_list))
d1$genes$ENTREZID<-ensemblentrez_list[m]

#get symbol that are mapped to enterz gene id 
sym<-org.Mm.egSYMBOL
mapped_symbol<-mappedkeys(sym)
entrezsymbol_list<-as.list(sym[mapped_symbol])
m2<-match(d1$genes$ENTREZID,names(entrezsymbol_list))
d1$genes$SYMBOL<-entrezsymbol_list[m2]
```
The goana function integrates GO over-representation testing in the R workflow while simultaneously correcting for gene length bias. goana is applied after DE genes have been defined and requires a list of Entrez gene IDs.
```
go<-goana(list(foldchange_entrezIDs),species="Mm")
```
Biomart was used to bind GO analysis directly to gene names and symbols for clear pathway characterization. 

```
genes.bm<-foldcount_df$genes
library(biomaRt)
mart<-useMart(biomart="ensembl",dataset= "mmusculus_gene_ensembl")
results<-getBM(attributes=c("ensembl_gene_id","external_gene_name","go_id","name_1006","definition_1006"),filters="ensembl_gene_id",values=genes.bm, mart=mart)
````

