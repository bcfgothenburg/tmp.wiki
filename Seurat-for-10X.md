## Dataset 

For this analysis we will be using the 9K brain-cells [dataset](https://support.10xgenomics.com/single-cell-gene-expression/datasets/2.1.0/neuron_9k) (download needs registration) from the E18 Mouse. The data was created by 10X. 

You can download the required files from the [GU-box](https://gubox.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca). Download the compressed folder `filtered_gene_bc_matrices.zip` and unzip it in a folder of your choice. 

Install the required packages `dplyr` and `seurat`. If you already have them installed it is enough to load them using the library function. 

```r
# install.packages('Seurat')
# install.packages("dplyr")

library(Seurat)
library(dplyr)
```
Set working path to directory containing the `filtered_gene_bc_matrices` folder.
```r
# change the path to the full path to your filtered_gene_bc_matrices folder

setwd("filtered_gene_bc_matrices/")

```
Read in the 10X data by putting the path to the `mm10` folder within `filtered_gene_bc_matrices`

```r
brain.data <- Read10X(data.dir = "filtered_gene_bc_matrices/mm10/")
```
Lets have a look at the dimensions of the `rawdata` from the `brain.data object`.  

```r
brain.data@Dim
```

> Q. How many genes and cells do you have in your filtered gene matrix? 

Next step is to create the `seurat object`. We are doing a first filtering step here were we only keep cells that have atlest 200 detected genes. For gene filtering we are keeping the genes that are found in atleast 3 cells. 

```r
brainobject <- CreateSeuratObject(raw.data = brain.data, min.cells = 3, min.genes = 200, 
    project = "10X_Mbrain")
```
Have a look at the created `brainobject`

```r
brainobject
```
> Q. How many genes and cells were removed in the import step? 

## Filtering

Create the `violin plots` that displays the amount of genes per cell and the umi-counts per cell. 

```r
VlnPlot(object = brainobject, features.plot = c("nGene", "nUMI"), nCol = 2)
```
> Q. How many genes are approximately detected on average in all the cells? 

Next step is to do a harsher filtering removing the cells that have a gene count of > 2 500 or < 200.  

```r
brainobject <- FilterCells(object = brainobject, subset.names = "nGene", low.thresholds = 200, high.thresholds = 2500)
```
Lets have a look at the dimensions of the newly filtered dataset. 

```r
dim(brainobject@data)
```

> Q. How many genes and cells do you have left in the filtered dataset?  

Save the filtered raw data as a matrix.  

```r
raw.filt<-as.matrix(brainobject@data)
row.names(raw.filt)<-row.names(brainobject@data)
```
## Normalization

Seurat uses a global scaling normalization method called `LogNormalize` that normalizes the gene expression measurments for each cell by the total amount of counts in the cell, multiply this by a scaling factor (10 000) and log transforms the results. This is similair to `cpm`. 

```r
brainobject<-NormalizeData(object = brainobject, normalization.method = "LogNormalize", scale.factor = 10000)

# Saving the normalized values to a matrix
Normalized<-as.matrix(brainobject@data)
row.names(Normalized)<-row.names(brainobject@data)

```

The filtered normalized values are saved under `data` in the `seurat object`. Have a look at the first 5 genes from the 5 first cells, raw counts vs Normalized counts.

```r
raw.filt[c(1:5),c(1:5)]
Normalized[c(1:5),c(1:5)]

```

It is important to make sure that your normalized data follows the correct distribution required for the suggested statistical test. You can rapidly investigate this by using a histogram. Plot the change of the distribution between the raw counts and the normalized counts. 

```r
par(mfrow=c(1,2))
hist(raw.filt, main="Filtered Raw", xlab="Raw", col = "red")
hist(Normalized, main = "Filtered Normalized", xlab="Norm", col="blue") 
```
> Q. What is the new range of count values that is most common after the normalization? 

The `dispersion plot` is for detecting the highest variable genes. The algorithm calculates the average expression and dispersion for each gene and places them into bins. A z-score is then calculated within each bin, this is for controlling the relationship between variability and average expression. These are the genes that will be used for creating the clusters. 

```r
par(mfrow=c(1,1))
brainobject <- FindVariableGenes(object = brainobject, mean.function = ExpMean, dispersion.function = LogVMR, x.low.cutoff = 0.0125, x.high.cutoff = 3, y.cutoff = 0.5)  
```
Count the amount of genes from the `var.genes` from the `brainobject`. 

```r
length(x = brainobject@var.genes)
```
> Q. How many genes did we detect as highly variable in the dataset? 

## Scaling

`Data scaling` is for removing sources of variation that are not of interest to you, this variation might be due to technical noice, batch effects etc. You can use multiple models to regress out the different variations, in the example below we are using the UMI counts to scale out depth dependend effects that were not removed in the first normalization. 

```r
brainobject <- ScaleData(object = brainobject, vars.to.regress ="nUMI",display.progress = FALSE)
```

## PCA  

Remember that the `PCA` is a linear algorithm. The idea is to find the first PC which captures the largest variation within the data. When that "dimension" is determined the second PC is set to be orthogonal to the first that has the highest variance among the possible outcomes.  

By default the most variable genes are used to calculate the PCs, those are the genes that we detected in the `FindVariableGenes` step. 

```r
brainobject <- RunPCA(object = brainobject, pc.genes = brainobject@var.genes, do.print = FALSE)
```
Next step is to visualize the `PCA`. Here we are using the first 2 dimensions to plot the common `PCA`. 

```r
PCAPlot(object = brainobject, dim.1 = 1, dim.2 = 2)
```
You can display the genes that pulls the highest variation in the different PCs. You can almost group these genes as biomarkers. You can get a quick overview of these by visualize them in a `heatmap`. 

```r
PCHeatmap(object = brainobject, pc.use = 1, cells.use = 500, do.balanced = TRUE, label.columns = FALSE)
```
All sources of variation are not captured in PC1 or PC2, there might also be interesting variation in the remaning PCs. 
Next step is to display the 10 most varianble genes from the first 12 PCS. 

```r
PCHeatmap(object = brainobject, pc.use = 1:12, cells.use = 500, do.balanced = TRUE, label.columns = FALSE, use.full = FALSE, num.genes = 10)
```

You can also save the most variable genes as a text file. Here we print the most 5 most variable genes (5 negative and 5 positive) from the first 5 PCs. 

```r
PrintPCA(object = brainobject, pcs.print = 1:5, genes.print = 5, use.full = FALSE) 
```

Change in the code so you print most variable genes from PC 10. 

> Q. Which are the 10 most variable genes from the PC10 (both directions)? 

Seurat clusters the cells based on the PC score therefore you need to know how many PCs to use for the `tSNE` clustering. 
You need to ask yourself how many PCs you need to capture the overall variation through the dataset. You can descide how many PCs to choose by looking at their standard deviation. You can estimate this by using the `bowelplot`, choosing the PCs you have before you detect a elbow in the graph. 

```r
PCElbowPlot(object = brainobject) 
```
> Q. How many PCs would you use throughout the rest of the clustering analysis? 

## Finding the clusters  

Next step is to sort the cells into clusters. Here we choose the first 15 PCs to do the calculation. The resolution is a parameter that determines the granularity of the clusters. If you increase the resolution you will detect more clusters. 

```r
brainobject <- FindClusters(object = brainobject, reduction.type = "pca", dims.use = 1:15, resolution = 0.6, print.output = 0, save.SNN = TRUE)
```
Your clusters are saved in the `brainobject` where every cell is sorted into a cluster. By using the level function in R you can display the different groups from `identity` in the `brainobject`.  

```r
levels(brainobject@ident)
```
> Q. How many clusters did you find? 

## tSNE

A `tSNE` is similair to the `PCA` and is used for dimensionality reduction and visualization. But unlike the `PCA` the `tSNE` search for patterns in a non-linear style. 

Next up is to plot the clusters that were detected in the `FindClusters` step into a `tSNE`. Lets display the `tSNE` plot for the first 15 PCs.

```r
brainobject <- RunTSNE(object = brainobject, dims.use = 1:15, do.fast = TRUE)
TSNEPlot(object = brainobject, do.label = T) # Add the labels to each clusters
```

## Cell Markers through the clusters 

You can use the clusters to detect specfic cluster markers. These markers can be used as potential cell markers. There are two ways of extracting the markers, you can compare one cluster to the rest.

```r
# Find markers of cluster 9 compared to the rest of the clusters 
cluster9.markers <- FindMarkers(object = brainobject, ident.1 = 9, min.pct = 0.25)
# min.pct, gene must be detected in atleast 25% in one of the two groups

# Print top 5 cluster 9 markers 
print(x = head(x = cluster9.markers, n = 5)) 
```
Or you can compare one cluster to another. Below we look at the differences between cluster 2 and 3.

```r
cluster2vscluster3.markers = FindMarkers(object = brainobject, ident.1 = 2, ident.2 = 3, min.pct = 0.25)
print(x = head(x = cluster2vscluster3.markers, n = 5)) 
```
You can summarize your findings by printing all cluster markers compared to the remaning cells. Display the top 3 most significant markers for all the clusters (with a positive foldchange). Note: This code takes some time to run. 

```r
brainobject.markers <- FindAllMarkers(object = brainobject, only.pos = TRUE, min.pct = 0.25, thresh.use = 0.25)
as.data.frame(brainobject.markers %>% group_by(cluster) %>% top_n(2, avg_logFC)) 
``` 

> Q. Olig1 is a marker for which cluster? What is the P-value? 

Olig1 is a known marker for oligodendrocytes. Displaying the counts in a `vioploin plot` gives a quick overview of the amount of counts (normalized) in all the different clusters. 

```r
VlnPlot(object = brainobject, features.plot = "Olig1")
```
When you have your cell markers you can colour your `tSNE` by the expression of these markers. Here we plot a couple of the highest variable genes detected throughout the clusters. Higher expression means a darker colour.  

```r
FeaturePlot(object = brainobject, features.plot = c("Pcp4", "Lhx6", "Htr3a", "Islr2", "Dok5", "Opcml", "Fabp7", "Olig1","Reln"), cols.use = c("grey", "red"), reduction.use = "tsne")
```
> Q. Which cluster is  Lhx6 a marker for? 

Finally we can visualize the top 5 markers (based on highest logfoldchange, significant) for each cluster. The values are filtered and normalized from the `brain object`. 

```r
top5 <- brainobject.markers %>% group_by(cluster) %>% top_n(5, avg_logFC)
DoHeatmap(object = brainobject, genes.use = top5$gene, slim.col.label = TRUE, col.low = "blue",col.mid = "grey",col.high = "red",remove.key = TRUE)
```

> Q. What does the red color in the heatmap mean? Low expression or high expression? 