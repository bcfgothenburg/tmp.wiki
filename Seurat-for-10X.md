## Dataset 

For this analysis we will be using 9000 brain cells from E18 Mouse. You find the data [here](https://support.10xgenomics.com/single-cell-gene-expression/datasets/2.1.0/neuron_9k). We will be using the Gene / cell matrix filtered.  

Data is also found on the bcf-server X:\Courses_seminars_dropin\Courses\HT18\Single_cell\Data

Install the required packages dplyr and seurat. If you already have them installed it is enough to load them using the library function. 

```
# install.packages('Seurat')
# install.packages("dplyr")

library(Seurat)
library(dplyr)
```
Set working path to directory containing the filtered_gene_bc_matrices folder 
```
# change the path to the full path to your filtered_gene_bc_matrices

setwd("/filtered_gene_bc_matrices")

```
Read in the 10X data by putting the path to the `mm10` folder within filtered_gene_bc_matrices

```
brain.data <- Read10X(data.dir = "filtered_gene_bc_matrices/mm10/")
```

Lets have a look at the dimensions of the brain.data rawdata object. 

```
brain.data@Dim
```

> Q. How many genes and cells do you have in your filtered gene matrix? 

Next step is to create the seurat object. We are doing a first filtering step here were we only keep cells that have atlest 200 detected genes. For gene filtering we are keeping the genes that are found in atleast 3 cells. 

```
brainobject <- CreateSeuratObject(raw.data = brain.data, min.cells = 3, min.genes = 200, 
    project = "10X_Mbrain")
```
Have a look at the created brainobject

```{r}
brainobject
```
> Q. How many genes and cells were removed in the importing step? 

## Filtering

Here we are creating the violin plots that shows the amount of genes per cell and the umi-counts per cell. 

```
VlnPlot(object = brainobject, features.plot = c("nGene", "nUMI"), nCol = 2)
```
> Q. How many genes are approximately detected on average in all the cells? 

Next step is to do a harsher filtering removing the cells that have a gene count of > 2 500 or < 200.  

```
brainobject <- FilterCells(object = brainobject, subset.names = "nGene", low.thresholds = 200, high.thresholds = 2500)
```
Lets have a look at the dimensions of the newly filtered dataset. 

```
dim(brainobject@data)
```

> Q. How many genes and cells do you have left in the filtered dataset?  

Saving the raw data filtered raw data as a matrix.  

```
raw.filt<-as.matrix(brainobject@data)
```
## Normalization

Seurat uses a global scaling normalization method called LogNormalize that normalizes the gene expression measurments for each cell by the total expression, multiplies this by a scaling factor (10 000) and log transforms the results. Similair to cpm counts. 

```
brainobject<-NormalizeData(object = brainobject, normalization.method = "LogNormalize", 
    scale.factor = 10000)
```

The filtered normalized values are saved under data in the seurat object. Below we are plotting the count distributions between the filtered dataset and the normalized filtered dataset. 

```
par(mfrow=c(1,2))
hist(raw.filt, main="Filtered Raw", xlab="Raw", col = "red")
hist(as.matrix(brainobject@data), main = "Filtered Normalized", xlab="Norm", col="blue") 
```
> Q. What is the new range of count values that is most common after the normalization? 

The dispersion plot is for detecting the highest variable genes. The algorithm calculates the average expression and dispersion for each gene and places them into bins. A z-score is then calculated within each bin, this is for controlling the relationship between variability and average expression. These are the genes that will be used for creating the clusters. 

```
par(mfrow=c(1,1))
brainobject <- FindVariableGenes(object = brainobject, mean.function = ExpMean, dispersion.function = LogVMR, x.low.cutoff = 0.0125, x.high.cutoff = 3, y.cutoff = 0.5)  #  Cut offs for displaying the variable genes. 
```
Counting amount of genes from the var.genes from the brainobject. 

```
length(x = brainobject@var.genes)
```
> Q. How many genes did we detect as highly variable in the dataset? 

## Scaling

Data scaling is for removing sources of variation that are not of interest to you, this variation might be due to technical noice, batch effects etc. You can use multiple models to regress out the different variations, in the example below we are using the UMI counts to scale out depth dependend effects that were not removed in the first normalization. 

```
brainobject <- ScaleData(object = brainobject, vars.to.regress ="nUMI",display.progress = FALSE)
```

## PCA  

By default the most variable genes are used, those are the genes that we detected in the FindVariableGenes step. First step is to do the PCA calculation. 

```
brainobject <- RunPCA(object = brainobject, pc.genes = brainobject@var.genes, do.print = FALSE)
```
Next step is to visualize the PCA. Here we are using the first 2 dimensions to plot the common PCA. 

```
PCAPlot(object = brainobject, dim.1 = 1, dim.2 = 2)
```
Maybe you are interested in to see which genes that pulls the highest variation in the different PCs. You can almost see these genes as biomarkers. You can get a quick overview of these by visualize them in a heatmap. 

```
PCHeatmap(object = brainobject, pc.use = 1, cells.use = 500, do.balanced = TRUE, label.columns = FALSE)
```
All sources of variation are not captured in PC1 or PC2, there might also be interesting variation in the remaning PCs. 
Next step is to display the 10 most varianble genes from the first 12 PCS. 

```
PCHeatmap(object = brainobject, pc.use = 1:12, cells.use = 500, do.balanced = TRUE, label.columns = FALSE, use.full = FALSE, num.genes = 10)
```

You can also save the most variable genes as a text file. Here we print the most 5 most variable genes (5 negative and 5 positive) from the first 5 PCs. 

```
PrintPCA(object = brainobject, pcs.print = 1:5, genes.print = 5, use.full = FALSE) 
```



