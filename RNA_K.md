## DE analysis (DESeq2)

Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. In this exercise you will try some different design options.

We will first use a publicly available dataset from the article by Felix Haglund et al., “Evidence of a Functional Estrogen Receptor in Parathyroid Adenomas”, J Clin Endocrin Metab, Sep 2012. The purpose of the experiment was to investigate the role of the estrogen receptor in parathyroid tumors. The investigators derived primary cultures of parathyroid adenoma cells from 4 patients. These primary cultures were treated with diarylpropionitrile (DPN), an estrogen receptor β agonist, or with 4-hydroxytamoxifen (OHT). RNA was extracted at 24 hours and 48 hours from cultures under treatment and control.

Copy the files "Para_samples.txt" and "counts_para.txt" to your local computer.
```
scp username@rudy.biomedicine.gu.se://home/teacher11/RNASeq/Para_samples.txt .
scp username@rudy.biomedicine.gu.se://home/teacher11/RNASeq/counts_para.txt .
```
Start ``R`` in your local computer.
Select your working directory (where you have the ``counts_para.txt`` file) by clicking: ``Session -> Set Working Directory -> Choose directory``

> Copy/paste the following code but try to understand what each line is doing

Load the program DESeq2 and read the count data ("counts_para.txt") and information about the samples ("Para_samples.txt").

```r
library(DESeq2)
counts <- read.delim("counts_para.txt")
head(counts) # look at the data
samples <-read.delim("Para_samples.txt")
samples # check what information you have about the samples 
samples$patient <-as.factor(samples$patient) # make sure patient number is not numeric

```
First run the following design:
```r
ds <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~treatment)
dst <- DESeq(ds)
data.frame(colData(ds)) # check data
resultsNames(dst) # check results
resDPN <-results(dst,name="treatment_DPN_vs_Control")
head(resDPN[order(resDPN$padj),], 10) # look at 10 most associated for DPN treatment
```
>Q Do you find any significantly (padj < 0.05) differentially expressed genes?

Now transform the data using varianceStabilizingTransformation in a form that make it more suitable for clustering and visualisation (Blind means the dispersion will not be recalculated). Then plot the results of a Principal Component Analysis:

```r
vsd <- vst(dst, blind = FALSE)
plotPCA( vsd, intgroup = c( "patient", "treatment"))

```

>Q What does the PCA plot tell you? What type of data cluster together?

Now we will try to do a paired analysis instead, since we have information for the same patient for different treatments (and in fact from two timepoints).

```r
dsp <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~patient + treatment)
dsp <- DESeq(dsp)
resultsNames(dsp) # check results

resDPN_paired <-results(dsp,name="treatment_DPN_vs_Control")
head(resDPN_paired[order(resDPN_paired$padj),], 10)

```
>Q Do you find any significant DEG now when using this paired design instead?

You can also check differences between the two treatments DPN and OHT using the contrast argument:

```r
DPN_OHT<-results(dsp,contrast=c("treatment","DPN","OHT"))
head(DPN_OHT[order(DPN_OHT$padj),], 10)
```
>Q Check how many genes have a adjusted p-value < 0.01?

```r
DPN_OHT_sig <- DPN_OHT[ which(DPN_OHT$padj < 0.01), ]
DPN_OHT_sig
```

Make list ordered by padj and then select top 20:
```r
DPN_OHT_order <-DPN_OHT[order(DPN_OHT$padj),]
res_top <- DPN_OHT_order[1:20,]
```

# Time course analysis

We will now look at a another dataset, that you can download from bioconductor. In the R terminal type:
```r
source("https://bioconductor.org/biocLite.R")
biocLite("fission")
```

In this example yeast was exposed to oxidative stress, and half of the samples contained a deletion of a locus that affects expression levels of the **atf21** gene. 

Load the data "fission" into R and look at the data:
```r
library("fission")
data("fission")  #load specified dataset
fission
```
>Q What information do you have in the columns of the dataset fission?
>Q How many genes are there in the dataset?

and then find out some more about the column data:
```r
data.frame(colData(fission))
```
>Q At how many time-points was the expression measured?

Remember it is important that the samples IDs are in the same order in colData and in the dataset.
Look at all colnames and compare to colData rows.

```r
colnames(fission)
rownames(colData(fission))
all(colnames(fission) == rownames(colData(fission)))
```
>Q Are the IDs in the same order?

We will first use a simple design where we just compare mutants and wild type not taken into account differences at specific time points:
```r
dds <- DESeqDataSet(fission, design=~ strain)
dds = DESeq(dds)
resultsNames(dds)
res <-results(dds,name="strain_mut_vs_wt")
```
This dataset has metadata (mcols) that you can use. Add symbol name to results table and sort by adjusted p-value (adjusted for multiple tests). Look at the 10 most differentially expressed genes:
```
res$symbol <- mcols(dds)$symbol
head(res[order(res$padj),], 10)
```
>Q Is the "atf21" gene, known to be affected, among the differentially expressed? 

Now we will transform data in a form that make it more suitable for clustering and visualisation:

```r
vsd <- varianceStabilizingTransformation(dds, blind = FALSE)
```
Then let's make a PCA in three different ways:
```r
plotPCA( vsd, intgroup = c( "strain"))
plotPCA( vsd, intgroup = c( "strain", "minute"))
plotPCA( vsd, intgroup = c( "strain","replicate"))

```
If you want to look at the plots together, try these commands:
```r
library(lattice)
library(gridExtra)
plotPCA( vsd, intgroup = c( "strain", "minute")) -> p1
p2 <- plotPCA( vsd, intgroup = c( "strain","replicate"))
plotPCA( vsd, intgroup = c( "strain")) -> p3
grid.arrange(p1,p2,p3)
```
>Q Try to analyse the plots. What can you conclude about the data? 

Now we will try another design formula that models the strain difference at time 0, the difference over time, and any strain-specific differences over time (the interaction term strain:minute ).
```r
ddsTC <- DESeqDataSet(fission, ~ strain + minute + strain:minute)
```
Then perform a likelihood ratio test (LRT), where we remove the strain-specific
differences over time. Genes with small p values from this test are those which at one or more timepoints after time 0 showed a strain-specific effect. Note therefore that this will not give small p values to genes that moved up or down over time in the same way in both strains.

```r
ddsTC <- DESeq(ddsTC, test="LRT", reduced = ~ strain + minute)
resTC <- results(ddsTC)
```
Add information about gene symbol to the results table:
```r
resTC$symbol <- mcols(ddsTC)$symbol
```
Sort the data by the last column "padj" and look at the 10 most significant genes
```r
head(resTC[order(resTC$padj),], 10)
```
We can make a plot looking at differences between groups for a certain gene over the time course.
``` r
library(ggplot2)
fiss <- plotCounts(ddsTC, which(resTC$symbol=="atf21"),
intgroup = c("minute","strain"), returnData = TRUE)
ggplot(fiss,
aes(x = as.numeric(minute), y = count, color = strain, group = strain)) +
geom_point() + geom_smooth(se = FALSE, method = "loess") + scale_y_log10()
```
>Q From this plot can you explain why you didn't see "atf21" among your most differentially expressed in your previous design?

If you want to look at differences for the specific time points you can a Wald test using the test argument:

```r
res30 <- results(ddsTC, name="strainmut.minute30", test="Wald")
res30[which.min(resTC$padj),]
```
We are now going to make a heat map with the log2 values from the Waldtest for the most significant genes found with the LRT test.

```r
library(pheatmap)
betas <- coef(ddsTC)
colnames(betas)
topGenes <- head(order(resTC$padj),20)
mat <- betas[topGenes, -c(1,2)]
thr <- 3
mat[mat < -thr] <- -thr 
mat[mat > thr] <- thr
pheatmap(mat, breaks=seq(from=-thr, to=thr, length=101),cluster_col=FALSE)
```

>Q Look at foldchanges between 0 and 15 min in the heatmap. Which 4 genes have the highest difference in foldchange at this timepoint between mutants and wild type?