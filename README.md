# Single-cell-RNA-sequencing-Analysis
This is a basic pipeline to perform single-cell RNA sequencing analysis for a sample dataset of Peripheral blood mononuclear cells (PBMCs)

The R script uses the  [Seurat](https://satijalab.org/seurat/) package to analyse the publicly available dataset `GSE115189` (from the [NCBI Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/)) for PBMCs from one healthy human donor processed using [10x Genomics v2 chemistry](https://cdn.10xgenomics.com/image/upload/v1660261286/support-documents/CG000108_AssayConfiguration_SC3v2.pdf). 

The following steps are performed during the analysis:
1. Quality Control
2. Normalisation
3. Identification of variable genes
4. Dimensionality Reduction (PCA, UMAP)
5. Clustering
6. Marker gene identification
7. Cell type Annotation (Manual)
