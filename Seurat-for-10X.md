``## Dataset 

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
Have a look at the dimensions of the brain.data rawdata object. 

```
brain.data@Dim

```


