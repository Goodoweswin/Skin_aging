# skin-Published-integreted_scrnaseq-2025  
source:GSE201333, HRA000395, GSE130973,GSE274955
sample：GSE201333- n=4, HRA000395- n=9 , GSE130973- n=5, GSE274955 n=3*2
workflow: pre-scrumble-merge-QC-scVI/harmony-findhvg-UMAP-kegg/go-cellchat-Nichenet
流程：fastp → STAR → featureCounts → DESeq2  

运行：snakemake --use-conda --cores 16

