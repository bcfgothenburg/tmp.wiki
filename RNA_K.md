# Differential Expression

In this exercise you will use an example dataset that you can download from bioconductor. In the R terminal type:
```
source("https://bioconductor.org/biocLite.R")
biocLite("fission")
```

In this example yeast was exposed to oxidative stress, and half of the samples contained a deletion of the gene **atf21**. 

Load DESeq2 and the dataset "fission" into R
```
library(DESeq2)
library("fission")
data("fission")  #load specified dataset

```
type:
```
fission
```
>Q What information do you have in the columns of the dataset fission?
>Q How many genes are there in the dataset?

and then find out some more about the column data:
```
data.frame(colData(fission))
```
>Q At how many time-points was the expression measured?

Remember it is important that the samples IDs are in the same order in colData and in the dataset.
Look at all colnames and compare to colData rows.

```
colnames(fission)
rownames(colData(fission))
all(colnames(fission) == rownames(colData(fission)))
```


