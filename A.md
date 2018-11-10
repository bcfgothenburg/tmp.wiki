# SmartSeq data analysis - an introduction

The aim with this practical is to introduce you to some R packages for the analysis of single cell RNAseq data (scRNAseq). In this section we will work with Smart-Seq data derived from single cells progressing through the cell cycle without prior syncrhonization. You can find more information about this study [here](https://www.sciencedirect.com/science/article/pii/S002228361730493X).

**Please have in mind that every scRNAseq project is different and since there are no golden standards yet, most of the analyses are tailored made. This is just an introduction of some of the data characteristics, principles and analyses that are general to many single cell sequencing applications.**

## The Data

The scRNA-seq data can be found at the ArrayExpress database at EMBL-EBI under accession number [E-MTAB-6142](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-6142/).
In total, we have 96 samples (cells), these were sorted according to cell cycle phases G1, S and G2/M obtaining 32 cells for each phase.

The Smart-seq2 protocol was used to generate the libraries and they were sequenced in an Illumina NextSeq500. ERCC  spike-in controls were used.

You can download the required files from the [GU-box](https://gubox.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca):
* raw_multiqc.html
* alignment_multiqc.html
* all.counts

## From QC to gene counts

For this section you will be interpreting the results from a series of processes. Most of the tools mentioned here, run in a Unix environment and you will not be running them, however we are providing you with the code to process one sample as an example. If you want to know more on how to run these tools, you can have look [here](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-II:-QC-and-data-preprocessing). 

### QC

A first step in any sequencing project is to check the quality of the sequencing data. 

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program
that generates general statistics from high throughput data (and pipelines), creating an HTML 
report per sample. To gather all the statistics from all the samples, we use [MultiQC](http://multiqc.info/), a tool that summarizes different types of analysis into a single report:

```
fastqc -o . G1_34.1.fastq
fastqc -o . G1_34.2.fastq
...
multiqc -i raw -n raw_multiqc .
```

Open the ``raw_multiqc.html`` report in a web browser and answer the following:

>Q1. Why are there 2 files from the same sample, for instance: S_99.1 and S_99.2? 

>Q2. Which sample has the higher amount of reads?

>Q3. Are there any samples labeled as "Failed" under the "Sequence Quality Histograms"? Would you keep those samples for further analysis?

>Q4. Why do all the samples "Failed" the "Per Base Sequence Content"? 

>Q5. Why do most of the samplers are labeled as "Warning" under the "Sequence Duplication Levels"?

>Q6. What does having "Adapter Content" mean?

### Filtering/trimming

The next step is to filter/trim our data based on its quality. There are different tools for doing this such as [FastX](http://hannonlab.cshl.edu/fastx_toolkit/), [Trim Galore!](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) and [PRINSEQ](http://prinseq.sourceforge.net/) among others. For this example, we used ``PRINSEQ``:

```
prinseq_lite -fastq G1_34.1.fastq -fastq2 G1_34.2.fastq \
     -min_len 20 \
     -min_qual_mean 20 \
     -ns_max_p 10 \
     -trim_qual_right 2 \
     -out_bad null \
     -out_good G1_34 
```
>Q7. Explain how we are filtering the data, according to the expression above

### Mapping

Once you have a really nice dataset, it is time to map our reads to the reference genome. When using ERCC controls, it is common to add all these sequences to the reference genome, so we can identify these reads and use them for normalization. 

There are different mappers for RNAseq data, the most common are: [Tophat](http://ccb.jhu.edu/software/tophat/index.shtml), [STAR](https://github.com/alexdobin/STAR) and [HISAT](https://ccb.jhu.edu/software/hisat2/index.shtml). For our example, ``STAR`` was used for the mapping and we used ``MultiQC`` again to compile the results:

```
STAR --genomeDir GRCh38.90_ECCR/StarIndex_2.5.2b \
     --readFilesIn G1_34.1.fastq G1_34.2.fastq \
     --outSAMtype BAM SortedByCoordinate \
     --outFileNamePrefix G1_34_ \
     --runThreadN 16  

multiqc -i alignment -n alignment_multiqc .
```

Open the ``alignment_multiqc.html`` report and answer the following:

>Q8. What is the range of "% Aligned" reads among your samples?

>Q9. What percentage of "Unmapped" reads do you have among your samples (approx)?  

### Feature counts

Now that we have our reads mapped to the reference genome, we need to count the amount of reads per gene. For that you can use [HTseq](http://htseq.readthedocs.io/en/master/count.html) or [featureCounts](http://bioinf.wehi.edu.au/featureCounts/), among others. These tools take a GTF file (a gene description text file) and counts the amount of reads on those regions. Here we used ``HTSeq`` and generated the ``all.counts`` file with a costume script:

```
htseq-count -f bam -r pos -s no -m union G1_34_Aligned.sortedByCoord.out.bam Homo_sapiens.GRCh38.90.ERCC.gtf
mergeCountsRNA.pl > all.counts
```
Open the ``all.counts`` file and inspect its content.

>Q10. What are the columns and rows? 

>Q11. How many samples(cells) we have? 

>Q12. How many genes and ERCC controls are quantified?

## Data analyses 

Now that you have generated the counts let's work with them using R. There are a lot of packages that can deal with single cell data and [this](https://github.com/seandavi/awesome-single-cell) is just one of many compilations.

> Copy/paste the following code but try to understand what each line is doing

For this practical we will be using the following packages:

* [SingleCellExperiment](https://bioconductor.org/packages/release/bioc/html/SingleCellExperiment.html): Methods to store data from single-cell experiments.

* [Scater](https://bioconductor.org/packages/release/bioc/html/scater.html): Collection of tools for quality control and visualization of single-cell RNAseq.

* [scran](http://bioconductor.org/packages/release/bioc/html/scran.html): Collection of tools for normalization, cell cycle phase assignment, batch effect correction marker gene identifacion for single-cel RNAseq.

### Loading data and packages

Start R in your local computer.

Select your working directory (where you have the ``all.counts`` file) by clicking: ``Session -> Set Working Directory -> Choose directory``

Load the libraries with the following code:

```r 

require("SingleCellExperiment")
require("scater")
library("scales")
library("scran")

# In case you need to install them

#if (!requireNamespace("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
#BiocManager::install("SingleCellExperiment", version = "3.8")

#if (!requireNamespace("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
#BiocManager::install("scater", version = "3.8")

#if (!requireNamespace("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
#BiocManager::install("scran", version = "3.8")

```

Read the data into R:

```r 

# read the file into a variable
counts <- read.delim("all.counts", header=TRUE, row.names=1, as.is=TRUE)

# display some lines of the variable to check the data
head(counts[1:10,1:5])

# calculating the dimensions of the variable
dim(counts)

```

>Q13. Do the dimensions of this matrix correspond to the numbers you got earlier, when you looked at the ``all.counts`` file?

## Data preparation

Let's add some information (metadata) to the counts, like the ``sample name`` and their corresponding ``phase``:

```r

# extracting the identifiers
cellIDs <- colnames(counts)
head(cellIDs)

# separating the sample_name from the cell_cycle annotation
cell_info <- strsplit(cellIDs, "_")
head(cell_info)

# assigning the sample name and the phase to variables that will be used later on
Cycle <- unlist(lapply(cell_info, function(x){x[1]}))
summary(factor(Cycle))

SampleNames <- unlist(lapply(cell_info, function(x){x[2]}))
head(SampleNames)

```

>Q14. How many cells do we have at each cycle phase?

Now we need to create an ``object`` with this data so it can be properly managed by the R packages we will be using:

```r

# adding the metadata
cell_annotation <- data.frame(cycle=Cycle, sample=SampleNames)

# adding the identifiers
rownames(cell_annotation) <- colnames(counts)

# creating the object
sce <- SingleCellExperiment(assays=list(counts=as.matrix(counts)), colData=cell_annotation)

# visualizing the object
sce

```

>Q15. What kind of information is it stored under the ``rownnames`` attribute? What metadata do we have (look under the ``ColData names`` attribute)

Remember that the dataset contains spike-ins, so let's track them and identify them as such:

```r

# Labelig spike-ins
isSpike(sce, "ERCC") <- grepl("ERCC-", rownames(sce))
sce

```

Note that the ``ERCC`` label is now under the ``spikeNames`` attribute.

An indicator of cell quality is the proportion of mitochondrial reads since they tell us about the integrity of the cells. Let's track them so we can look at them later on:

```r

# Labeling some mitochondrial genes
isSpike(sce, "MT") <- rownames(sce) %in% c("ENSG00000198899", "ENSG00000198727", "ENSG00000198888", "ENSG00000198886", "ENSG00000212907", "ENSG00000198786", "ENSG00000198695", "ENSG00000198712", "ENSG00000198804", "ENSG00000198763", "ENSG00000228253", "ENSG00000198938", "ENSG00000198840")
sce

```

As you can see, the mitochondrial annotation ``MT`` is also under the ``spikeNames`` attribute.

## QC metrics

With ``scater`` we can generate some general QC metrics:

```r

sce <- calculateQCMetrics(sce, feature_controls=list(ERCC=isSpike(sce, "ERCC"), MT=isSpike(sce, "MT")))
sce

```

>Q16. How many metrics were calculated? Hint: Look under the ``colData`` attribute 

To display these metrics run:

```r

colnames(colData(sce))

```

## Cell quality

Now let's identify poor quality cells so we can clean out the dataset. Some useful metrics include:

* Library size: This is defined as the total sum of counts across all genes. Cells with small amount of reads are a signal of failure during the capture step in the library preparation. 

* Number of detected genes: Cells with very few expressed genes/High amount of dropouts indicate a lack of transcript diversity and therefore a poor capture. 

* Proportion of spike-in: High proportions of spike-in indicate that endogenous RNA has been lost during processing (e.g., due to cell lysis or RNA degradation).

* Proportion of MT genes: High proportions of  mitochondrial genes indicate the loss of cytoplasmic RNA (e.g., perforated cells).


```r

# Four plots in the same window
par(mfrow=c(2,2))

# plotting library size
hist(sce$total_counts, breaks=20, xlab="Library sizes", ylab="Number of cells", col="chartreuse4", main="", border=FALSE ,xlim=c(0,3.5e6))

# ploting number of detected genes
hist(colSums(counts(sce)>0), breaks=10,xlim=c(1000,60000),  col="skyblue", main="", border=FALSE, xlab ="Number of genes", ylab="Number of cells")
hist(colSums(counts(sce)==0), breaks=10, col="pink", main="", border=FALSE, xlab ="Number of dropouts", ylab="Number of cells", add=TRUE)
legend("center", cex=0.7, legend=c("Detected","Drop-outs"), fill=c("skyblue","pink"), border=FALSE, box.col=FALSE)

# plotting % of ERCC
hist(sce$pct_counts_ERCC, breaks=10, xlab="Spike-in prop. (%)", ylab="Number of cells",  col="darkorange2", main="", xlim=c(0,10), border=F)

# plotting % of MT genes
hist(sce$pct_counts_MT, breaks=10, xlab="Mitochondrial prop. (%)", ylab="Number of cells", col="darkorange2", main="", xlim=c(0,10), border=F)

```

>Q17. What can you conclude from these metrics?

Now if we compare these metrics wih respect to the detected genes, we could identify discrepancies that may be due to technical differences, like difference between batches:

```r

par(mfrow=c(2,2))

# setting colors according to phase
my.palette=c("blue", "red", "green") 
my.color=rep(my.palette, summary(factor(Cycle)))

# plotting expressed genes vs library size 
plot(sce$total_features_by_counts, sce$total_counts/1e6, xlab="Number of expressed genes", ylab="Library size (millions)", pch=19, col=my.color)

# plotting expressed genes vs ERRC
plot(sce$total_features_by_counts, sce$pct_counts_ERCC, xlab="Number of expressed genes", ylab="ERCC proportion (%)", pch=19, col=my.color)

# ploting expressed genes vs MT
plot(sce$total_features_by_counts, sce$pct_counts_MT, xlab="Number of expressed genes", ylab="Mitochondrial proportion (%)", pch=19, col=my.color)
    
# adding a legend
plot(0, type='n', axes=FALSE, ann=FALSE)
legend("center", legend=c("G1","G2.M","S"), fill=my.palette, border=FALSE, box.col=FALSE)
    
```

Our data was sequenced in one single run, so it is difficult to assess any batch effect. However if you would have this dataset instead: <img src="https://github.com/bcfgothenburg/HT18/blob/master/batch.png" width="50%">

>Q18. What are your conclusions on the sample ``A.r2``?


### Cell classification

Before filtering our datset, we can use ``scran`` to classify our cells into the different cell cycle phases based on the gene expression data. In general terms, the package contains a pre-trained dataset of marker pairs that is used to predict the cell cycle phase.

Let's see how our cells are classified:

```r

# setting seed to get same results every time
set.seed(100)

# loading the pre-trained dataset
pairs <- readRDS(system.file("exdata", "human_cycle_markers.rds", package="scran"))

# classifying the cells
assignments <- cyclone(sce, pairs, gene.names=rownames(sce))
head(assignments$scores)

# adding the classification to our object
sce$phases <- assignments$phases

# plotting theG1 and G2/M scores
par(mfrow=c(1,1))
plot(assignments$score$G1, assignments$score$G2M,xlab="G1 score", ylab="G2M score", pch=19)

```
Cells are classified into the different phases as follows:

* G1 phase: if the G1 score is above 0.5 and the G2/M score is below 0.5
* G2/M phase: if the G2/M score is above 0.5 and the G1 score is below 0.5
* S phase: if both scores are below 0.5
* Unknown: if both scores are above 0.5

>Q19. How many cells were classified to each phase? Hint: use ``table(sce$phases)``

To assess the classification let's add some color:

```r

# plotting G1 vs G2M scores
plot(assignments$score$G1, assignments$score$G2M, xlab="G1 score", ylab="G2M score", pch=19 ,col=my.color)

# coloring the different sections
rect(0.5,-0.1,1.1,0.5, col= rgb(0,0,1,alpha=0.1),border=FALSE)
rect(-0.1,0.5,0.5,1.1, col= rgb(1,0,0,alpha=0.1),border=FALSE)
rect(-0.1,-0.1,0.5,0.5, col= rgb(0,1,0,alpha=0.1),border=FALSE)

# adding a legend
legend(0.1,0.2, legend=c("G1","G2.M","S"), fill=my.palette, border=FALSE, box.col="white", cex=0.6)

```

>Q20. How did the classifier performed?

_NOTE:The classifier may not be accurate for data that are substantially different from those used in the training set, e.g., due to the use of a different protocol. In such cases, we should construct a custom classifier from our own training data!_

## Outliers detection

Detecting outliers is not a trivial task, every experiment is different and therfore a lot of fine-tuning is needed. We should however, aim to remove clear outliers but still be conservative enough to avoid excluding cells/genes whose difference is due to the true biology. 

* Number of detected genes: If we plot the number of the detected genes vs its corresponding rank we often observe a point of sudden drop (a shoulder). Numbers below that point might indicate damaged cells:


```r

plot(rank(-colSums(counts(sce)>0)), colSums(counts(sce)>0), pch=19, xlab="Cell rank" ,col= my.color, ylab="Number of detected genes")

```

Draw a line where you think the ``shoulder`` happens. Hint: use ``abline(h=SHOULDER, col="red", lty=2)`` replace SHOULDER with the y-coordinate where you want to place the threshold.


* Fraction of MT reads: As we said before high fractions of mitochondrial reads might indicate damaged cells. Here we can set a threshold where the fraction of MT reads appear to rise sharply:


```r

plot(rank(sce$pct_counts_MT), sce$pct_counts_MT, col=my.color, pch=19, xlab="Cell rank",ylab="% of MT reads")

```

Draw a line where you consider the ``sudden rise`` happens. Hint: use ``abline(h=RISE, col="red", lty=2)`` replace RISE with the y-coordinate where you want to place the threshold. 


Now let's put the thresholds together. Remember to replace your thresholds accordingly:


```r

plot(colSums(counts(sce)>0), sce$pct_counts_MT, xlab="Number of detected genes", ylab="Mitochondrial proportion (%)", pch=19,col=my.color)
abline(h=RISE, col="red", lty=2)
abline(v=SHOULDER, col="red", lty=2)
text(6000, 3, "low genes detected")
text(8700, 6.5, "higg MT content")

```

>Q21. How many cells would you remove with your thresholds?

As you could experience setting thresholds is always tricky. Another method to do this is to use the median absolute deviation (MADs) which uses the median value of each metric across cells as a reference point. Usually, cells that are more than 3 MADs below the median of a certain metric should be removed.

```r

# identifying outliers due to the library size
libsize.drop <- isOutlier(sce$total_counts, nmads=3, type="lower", log=TRUE)

# identifying outliers due to the number of genes detected
feature.drop <- isOutlier(sce$total_features_by_counts, nmads=3, type="lower",log=TRUE)
    
# identifying outliers due to the % of spike-in
spike.drop <- isOutlier(sce$pct_counts_ERCC, nmads=3, type="higher")
    
# Selecting cells to keep
keep <- !(libsize.drop | feature.drop | spike.drop)

# annotating the cells to keep in our dataset
sce$PassQC <- keep

# subsetting only the cells to keep
sce <- sce[,keep]
sce

```

>Q22. How many cells were removed? Hint: You can run this code to know how many cells failed for each metric 

```
data.frame(ByLibSize=sum(libsize.drop), ByFeature=sum(feature.drop), BySpike=sum(spike.drop), Remaining=sum(keep))
```

>Q23. What differences do you see between both filtering strategies?

## Gene-level expression metrics 

Our aim here is to remove genes that do not offer any information, such as lack of biological variance.

### Highly expressed genes

Now let's investigate the top expressed genes. We would expect to find ribosomal or mitochondrial proteins among these top genes as well as those genes related to the biology of our experiment. However we should not see spike-ins, which would indicate that too much spike-in was used during the library preparation. 

```r

# plotting top 20 most expressed genes
fontsize <- theme(axis.text=element_text(size=6), axis.title=element_text(size=12))
plotHighestExprs(sce, n=20) + fontsize

```

>Q24. Are there any mitochondrial or ribosomal genes in the top 20 expressed genes? Do you have any spike-ins? Hint: You can use [BioMart](https://www.ensembl.org/index.html) to convert the Ensembl IDs.

### Low abundance genes

Genes that have zero or near-zero counts do not conatin much information for reliable statistical testing and they increase the severity of the multiple testing correction.

There are different ways to define a low-abundant gene. Here we will use the average count. In this example we are removing genes with average count equal or less than 1:

```r

# calculating average counts
ave.counts <- calcAverage(sce, use_size_factors=FALSE)
head(ave.counts)

# plotting the average counts 
hist(log10(ave.counts), breaks=50, main="", col="skyblue", border=FALSE, xlab=expression(Log[10]~"average count"))

# selecting genes to keep
to.keep <- ave.counts >= 1
sce <- sce[to.keep,]
summary(to.keep)

```
>Q.25 How many genes were removed?

Also, genes that are expressed in very few samples are often not interesting as they may be driven by amplification artifacts. So we remove genes that are expressed in fewer than N cells:

```r

# extracting the number of cells with expressed genes
num.cells <- nexprs(sce, byrow=TRUE)
head(num.cells)

# visualizing the average counts across cells
ave.counts <- calcAverage(sce, use_size_factors=FALSE)
smoothScatter(log10(ave.counts), num.cells, ylab="Number of cells", xlab=expression(Log[10]~"average count"))

# removing genes that are not expressed in at least 5 cells
to.keep <- num.cells > 5
sce <- sce[to.keep,]
summary(to.keep)

```

>Q.26 With how many genes will we be analyzing?

## Normalization

Normalization is required to eliminate cell-specific biases (capture efficiency, sequencing depth) prior to downstream quantitative analyses. We assume that most genes are not differentially expressed and any systematic difference should be removed. For this we use ``size factors`` which need to be calculated for the cells and spike-in separately.

```r

# computing size factors for cells
sce <- computeSumFactors(sce)
head(sizeFactors(sce))

# plotting the size factors
plot(sce$total_counts/1e6, sizeFactors(sce), log="xy", xlab="Library size (millions)", ylab="Size factor", col=my.color, pch=19)
legend("topleft", legend=c("G1","G2.M","S"), fill=my.palette, border=FALSE, cex=0.9)

# computing size factors for spike-in
sce <- computeSpikeFactors(sce, type="ERCC", general.use=FALSE)

```

>Q27. What does a factor of 0.5932101 mean?

Then we use these size factors to normalize our counts:

```r

# normalizing step
sce <- normalize(sce)
sce

# comparing counts vs logcounts
counts(sce)[1:5,1:3]
logcounts(sce)[1:5,1:3]

```

Note that the ``logcounts`` are now under the ``assays`` attribute.


To remove the technical noise, we need first to model it. We use the spike-ins which should not show any biological variability. Here we fit a mean-dependent trend to the spike-ins and use this as an estimate for the noise, which then is substracted from the total variance of each gene:

```r

# Fitting the mean dependent trend
var.fit <- trendVar(sce, parametric=TRUE, loess.args=list(span=0.3))

# Substracting the noise
var.out <- decomposeVar(sce, var.fit)
head(var.out)

# plotting the mean log-expresion vs the variance
plot(var.out$mean, var.out$total, pch=16, cex=0.6, xlab="Mean log-expression", ylab="Variance of log-expression")

# adding the trend
curve(var.fit$trend(x), col="dodgerblue", lwd=2, add=TRUE)

# identifying the spike-ins
cur.spike <- isSpike(sce)
points(var.out$mean[cur.spike], var.out$total[cur.spike], col="red", pch=16)

```

The blue line represents the mean-dependent trend fitted to the variances of the spike-in transcripts (red). Endogenous genes are in black.
 
>Q28. Does the trend corresponds to the spike-in variances?

Once the technical noise is modeled, we can use principal components analysis (PCA) to remove random technical noise:

```r

# removing teachnical noise
sce <- denoisePCA(sce, technical=var.out)
sce

```
Note that ``PCA`` is no under the ``reducedDimNames`` attribute.

The removal of batch effects is another importan step. This can be done by applying the ``removeBatchEffect()`` function from the [limma package](https://bioconductor.org/packages/release/bioc/html/limma.html), however for our example, we are not removing the batch effect since our samples were all sequenced in the same run.

## Visualization

Now it is time to visualize the relationships between cells. 

### PCA

We assume that cells with similar expression profiles should be located close together in a PCA plot, and far apart if they are dissimilar: 

```r

# plotting a PCA
plotReducedDim(sce, use_dimred="PCA", ncomponents=3, colour_by="cycle") + fontsize    
```

>Q29. Do you think there is a good separation among our cells?

### t-SNE

Another widely used approach for dimensionality reduction is the t-stochastic neighbour embedding (t-SNE) method. It tends to work better than PCA for separating cells in a more diverse populations due to its non-linear capture. However it requires more computional effort and the setting of random parameters such as the seed and the perplexity.

```r

# t-SNE with perplexity 5
set.seed(100)
out5 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=5), colour_by="cycle") + fontsize + ggtitle("Perplexity = 5")

# t-SNE with perplexity 10
set.seed(100)
out10 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=10),
    colour_by="cycle") + fontsize + ggtitle("Perplexity = 10")

# t-SNE with perplexity 20
set.seed(100)
out20 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=20),
    colour_by="cycle") + fontsize + ggtitle("Perplexity = 20")

# t-SNE with perplexity 30
set.seed(100)
out30 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=30),
    colour_by="cycle") + fontsize + ggtitle("Perplexity = 30")

# gathering all graphs
multiplot(out5, out10, out20, out30, cols=2)

```
    
>Q30. Which perplexity value do you think gives the best representation of the data?

Let's save the best t-SNE. Remember to replace the PERPLEXITY for the value that you have chossen:

```r

# saving the t-SNE
set.seed(100)
sce <- runTSNE(sce, use_dimred="PCA", perplexity=PERPLEXITY)
reducedDimNames(sce)

```

### Difussion map

This dimensionality reduction technique places cells along a continuous trajectory and is suited for visualizing graduated processes like differentiation:

```r

# plotting the difussion map
set.seed(100)
plotDiffusionMap(sce, colour_by = "cycle")

# saving the difussion map
sce <- runDiffusionMap(sce, use_dimred="PCA")
reducedDimNames(sce)

```

## Detecting marker genes between clusters

We could identify clusters of cells based on their expression profiles, however we already have the cells clustered so we will skip this step. Just have in mind that it can be done.

So let's identify genes that could help us differentiate the clusters, or in our case, the phases. These genes are called markers and they are identified by using the Welch t-test on the expression values for every gene between clusters. Usually the top differentially expressed genes are good markers candidates:

```r

# checking our clusters
table(sce$cycle)

# defining our clusters
clusters<-rep(c("1","2","3"), table(sce$cycle))
sce$cluster <- factor(clusters)
sce

# finding gene markers according to our clusters
markers <- findMarkers(sce, clusters)

# extracting cluster 1 vs 2 and 3
markers.set <- markers[["1"]]
head(markers.set)

```

>Q31. How many markers are statistically significant? Hint: Run ``table(markers.set$FDR<0.01)``

Let's visualize the top 20 markers:

```r

# selecting the top 20 markers
top.markers <- rownames(markers.set)[markers.set$Top <= 20]
top.markers

# ploting a heatmap
plotHeatmap(sce, features=top.markers, columns=order(sce$cluster), colour_columns_by="cycle", fontsize_col=5, cluster_cols=FALSE, center=TRUE, symmetric=TRUE, zlim=c(-5, 5), main="Top marker genes") 

```

Rerun the plotting, but use ``cluster_cols=TRUE``

>Q32. Are the cells correctly clustered by phase? 

We can also visualize general gene expression patterns:

```r

# selecting the top 10 marker genes
top10= head(which(rownames(sce)%in%top.markers),10)

# plotting exp. profiles of the top 10 marker genes
plotExpression(sce, rownames(sce)[top10])

# plotting exp. profiles per phase
plotExpression(sce, rownames(sce)[top10], colour_by = "cycle", shape_by = "cycle", exprs_values="logcounts", log2_values = TRUE , xlab="Top genes")
````
and overlay the expression of other genes:

```r

# plotting exp. profiles of ENSG00000144354 per phase
plotExpression(sce, rownames(sce)[head(which(rownames(sce)%in%top.markers),10)], colour_by = "cycle", shape_by = "cycle", exprs_values="logcounts", log2_values = TRUE , xlab="Top genes", size_by = "ENSG00000144354")

# plotting exp. profiles of ENSG00000137135 per phase
plotExpression(sce, rownames(sce)[head(which(rownames(sce)%in%top.markers),10)], colour_by = "cycle", shape_by = "cycle", exprs_values="logcounts", log2_values = TRUE , xlab="Top genes", size_by = "ENSG00000137135")

```

>Q33. Visually, in which cell cycle phase do ENSG00000144354 seem to have a higher expression? What about ENSG00000137135 ?

Or just visualize gene expression versus the cell cycle phase:

```r

# plotting genen expression profiles per phase
plotExpression(sce, c("ENSG00000144354","ENSG00000137135","ENSG00000075218","ENSG00000105556"),  x = "cycle", exprs_values = "counts", colour = "cycle", show_median = TRUE, xlab = "cycle", log = TRUE)

```

>Q34. Which genes can be used to distinguish between the phases?

**Now you have an idea of the basic steps towards analyzing single-cell data. Remember that there are no golden standards and this is an active area of development. Before working with your data be sure to check what is out there!**

******

NOTE: This practical was based on the content of the following great resources:

1. http://research.fhcrc.org/content/dam/stripe/sun/software/scRNAseq/scRNAseq.html

2. https://bioconductor.org/packages/devel/workflows/vignettes/simpleSingleCell/inst/doc/work-1-reads.html

3. http://hemberg-lab.github.io/scRNA.seq.course/biological-analysis.html

4. https://github.com/ppapasaikas/ECCB2018_SC

