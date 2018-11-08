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