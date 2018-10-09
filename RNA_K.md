# Differential Expression

In this exercise you will use an example dataset that you can download from bioconductor. In the R terminal type: `source("https://bioconductor.org/biocLite.R")`\
`biocLite("fission")`

In this example yeast was exposed to oxidative stress, and half of the samples contained a deletion ofthe gene **atf21**. 

Load DESeq2 and the dataset "fission" into R
`library(DESeq2)`\
`library("fission")`\
`data("fission")  #load specified dataset`\
