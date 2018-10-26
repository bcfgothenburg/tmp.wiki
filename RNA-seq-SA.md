### RNA seq Processing 

As you have already performed the quality filtering and alignment step we are taking on the analysis from the alignment files. 

Your task is to hand-in an answer to all the questions below. 

>Q. What are the typical steps you perform to obtain the alignment file? 

Create the folders db, Alignment and Counts in your home directory 

```
mkdir db
mkdir Alignments
mkdir Counts
```

Create links to the following files to your created folders 

```
# Links to the Alignment files to your Alignments folder
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam Ctrl1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam Ctrl2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam Ctrl3Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam Ctrl4Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam Ctrl5Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam VL1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam VL2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam VL3Aligned.sortedByCoord.out.bam

# Links to the index files to your Alignments folder 

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam.bai Ctrl1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam.bai Ctrl2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam.bai Ctrl3Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam.bai Ctrl4Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam.bai Ctrl5Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam.bai VL1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam.bai VL2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam.bai VL3Aligned.sortedByCoord.out.bam.bai

# Links to the database files to your db folder 

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/db/hg19_RefSeq.bed
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/db/Homo_sapiens.GRCh37.75_chr21.gtf

# Links to the Count files to your Count folder 

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/Ctrl1.ens.counts Ctrl1.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/Ctrl2.ens.counts Ctrl2.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/Ctrl3.ens.counts Ctrl3.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/Ctrl4.ens.counts Ctrl4.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/Ctrl5.ens.counts Ctrl5.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/VL1.ens.counts VL1.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/VL2.ens.counts VL2.ens.counts
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts/VL3.ens.counts VL3.ens.counts

```

## The Data

For the first part we will be using samples that investigates Leishamias, which is a disease caused by protozoan parasites of the genus Leishmania. The raw data (``fastq`` files) were downloaded from [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) under the project ``E-MTAB-4902``. 

These are the samples used:
	
| Run Accession | Type                   | ID    |
|---------------|------------------------|-------|
| ERR1523942    | Normal                 | Ctrl1 |
| ERR1523943    | Normal                 | Ctrl2 |
| ERR1523944    | Normal                 | Ctrl3 |
| ERR1523945    | Normal                 | Ctrl4 |
| ERR1523946    | Normal                 | Ctrl5 |
| ERR1523947    | Visceral Leishmaniasis | VL1   |
| ERR1523948    | Visceral Leishmaniasis | VL2   |
| ERR1523949    | Visceral Leishmaniasis | VL3   |

You can find the article [here](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446)

## Alignment QC Samtools

[Samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statisics. Use [samtools](http://www.htslib.org/doc/samtools.html) to create flagstat files and idxstat files for all samples. Merge the reports using multiqc. Have a look at the multiqc output.

Remember how to use a loop to run a command on multiple samples. See below how you can do it for the flagstat command. Try this for the idxstat command as well. 

```
for i in  *sortedByCoord.out.bam; do  samtools flagstat $i >  ${i%.bam}.flagstat;done
```

>Q. Which samples has the largest amount of total reads? How many reads? 

>Q. Do you think the people involved in the study are male or female? Can you say this using multiqc? 

The header of the alignmentfile contains information of present chromosomes but also how the command line for the sample was run. This can be handy if you don't know how the alignment was created. Use samtools view  with the flag -H to display the header. 

>Q. Give me the commandline that created the alignment of VL2. 

## Alignment QC using RseqC 

[Rseqc](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

The script infer_experiment.py from [Rseqc](http://rseqc.sourceforge.net/) is really handy when you want information about what kind of sequencing strategies that have been used (paired end, single end, stranded, non stranded). 

>Q. Run the script infer_experiment.py on one of the alignments (You can find it in the script folder). You can use the following reference bed file (/home/teacher11/Analysis_of_NGS_data_RNA_seq/db/hg19_RefSeq.bed). What did you find out about the experiment? 

Sometimes you can have problem with the RNA beeing fragmented. You can detect this by having more coverage over the RNA at one end compared to the other. You can display this using the script geneBody_coverage.py. The fragmentation analysis is really slow so to save time I have run it for you. Have a look at the file /home/teacher11/Analysis_of_NGS_data_RNA_seq/geneBodyCoverage.curves.pdf. 

>Q. Do you think we have a problem with fragmentation? 

## Working with the bam file

[Samtools](http://www.htslib.org/doc/samtools.html) is a good program for displaying and filtering the your alignment files. 

Use samtools view with the flag for filter (-f) to extract all the unmapped reads from the alignmentfile Ctrl1Aligned.sortedByCoord.out.bam and save to a new file. You can use [this](https://broadinstitute.github.io/picard/explain-flags.html) page to find the correct value to f. The flag values are found in the second column in the alignment file and contains the properties of the different reads (mapped, unmapped, first in pair, mapping strain etc)  

>Q. How many unmapped reads do you have in sample Ctrl1Aligned.sortedByCoord.out.bam? 

From the unmapped file get the sequence from ERR1523942.5750075 and [blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome) it towards the nr database. 

>Q. What did you find out about the read? 

Use [Samtools](http://www.htslib.org/doc/samtools.html) to grep for read ERR1523948.6246788 in the alignmentfile VL2. This will give the both pairs of that read. 

For the first in pair read (rember [this](https://broadinstitute.github.io/picard/explain-flags.html) page) have a look at the cigar (column 6). The cigar from the alignmentfile contains information about how the read mapped. 

>Q. M in the cigar means matches and N means that there has been a skip in the alignment compared to the reference. The N is common in RNA-seq. Why do you think that is? Tip: Remeber that we are mapping towards the entire reference genome. Not the transcriptome. 

Next have a look at the second in pair read. Here you can find an S and an M in the cigar string. S stands for softclipping, meaning that the first part of the read is clipped away while the second part of the read mapps perfectly. This might be indications of many things, there might be a drop in the sequencing quality, problem in the alignment but this might also be a clue about possible fusions (one part of the gene being inserted somewhereelse in the genome). Have this in mind when we are going to the following section about IGV. 

## IGV 

Load one alignment file into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alingment file and the indexed file in the same folder. Then zoom into your favourite gene (Make sure that your gene have some coverage).  

>Q. Use IGV to see view if your alignment is stranded or not. Does igv support what you found using the infer_experiment.py script? 

Remeber that we talked about softclipping in the section below? Go to preferences to only view the sofclipped reads. 

>Q. Can you find any regions with a large depth of softclipped reads? 

## Counting

Next step is to count the amount of reads aligned towards the genes in the reference genome. To save time we only focus on chromosome 21. 

Extract all the reads that mapps towards chromsome 21 for one sample of your choosing and save them as a samfile. 

There are multiple tools to extract the gene counts, here we are focusing on [HTseq](https://htseq.readthedocs.io/en/release_0.10.0/). 

Use Htseq-count to count amount of reads mapped to genes to chromsome 21 for your sam file that you created. Use the reference gtf file that you created a link towards in the beginning of the tasks (Homo_sapiens.GRCh37.75_chr21.gtf). A gtf file is a file containing feature coordinates in the reference genome.  

Obs! Please ignore the warnings from htseq that tells you about missing pairs. This is because you only extracted reads towards chromosome 21. The missing pairs are mapping towards other chromsomes. 

>Q. How many genes do you have in the count file that have no expression? 
 
>Q. Which gene have the highest amount of count? 

Have a look at end of the count file. Here is statistics about the alignment and how many reads that were mapping towards annotated features. Always have a look at these last rows when you have the output from htseq but before you start running the statistical analysis remove them so these numbers won't affect the following steps. 

Deseq2 needs a count matrix as input meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. Go to the count folder and merge all the count files using the command paste (paste merges all count tables, before using paste you need to know that the gene tables are in the same order and contains the same amount of data). 

The next step is to analyse the data in DEseq2. To learn to process paired data and time series data we choose two other datasets. If you are curious on the statistical analysis of this dataset you can come back here to analyse it using the code below. This is totally optional. You dont have to hand in anything for optional part. 

### Optional Statistical Analysis Leishmania 

Here you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

Start ``R`` in your local computer.

Select your working directory (where you have the ``geneCounts.txt`` file) by clicking: ``Session -> Set Working Directory -> Choose directory``

> Copy/paste the following code but try to understand what each line is doing

Load the following libraries:

```r
library(DESeq2)
library(pheatmap)
library(biomaRt)
```
Let's define the metadata for our samples, this will set the colors to be displayed in our graphs and define the grouping for the analysis:

```r
# Defining the sample names 
sampleNames <- c("Ctrl1", "Ctrl2", "Ctrl3", "Ctrl4", "Ctrl5", "VL1", "VL2", "VL3")

# Defining the sample grouping
conditionNames <- data.frame(condition = c("Ctrl", "Ctrl", "Ctrl", "Ctrl", "Ctrl", "VL", "VL", "VL"))

# Defining the Control and the Visceral Leishmaniasis group for plotting
annotation_col <- data.frame(
  Type = c("Ctrl", "Ctrl", "Ctrl", "Ctrl", "Ctrl", "VL", "VL", "VL")
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Type = c(Ctrl="cadetblue2", VL="deeppink3")
)

rownames(annotation_col) = sampleNames
```

Now we load the gene counts:

```r
# Reading the sample information 
counts <- read.table("geneCounts.txt", header=TRUE, row.names=1, sep="\t", as.is=TRUE)
head(counts)
```

And construct the main data object. The ``DESeqDataSetFromMatrix`` function constructs a DESeq2 data set object. This  integrates the counts, the samples description and the experimental design:
 
```r
# Creating the DESeqDataSet
dds <- DESeqDataSetFromMatrix(countData=counts, colData=conditionNames, design =~condition)
head(dds)
```

One of the first things that we need to do is to assess the overall similarity between the samples. We can create a PCA plot:

```
# Data transformation
rld <- rlogTransformation(dds)

# Ploting PCA
plotPCA(rld)
```

Or we can look at the Euclidean distance:

```r
# Calculating distance among samples
sampleDist <- dist(t(assay(rld)))
sampleDistMtx <- as.matrix(sampleDist)

# Plotting the distances
pheatmap(sampleDistMtx, cluster_rows=sampleDist, cluster_cols=sampleDist, main="Sample distances", fontsize_row=12, annotation_col=annotation_col, annotation_colors=annotation_colors)
```

Now we can proceed with the differential expression testing. The ``DESeq`` function does all the hard work, it basically performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups

```r
# DE test
dds <- DESeq(dds)
head(dds)

# Extracting the results
res <- results(dds)
head(res)
```

Remember that since we are doing a lot of tests, as many as genes in our experiment, we need to correct our pvalues. ``DESeq`` already did this while testing for differences among our groups, so let's create a histogram of these adjusted pvalues and an MA-plot to inspect if there is any enrichment of DE genes:

```r
# Padjusted histogram
hist(res$padj, breaks=100, col="skyblue", border="slateblue", main="VL_vs_Ctrl", xlab="padj")

# MA-plot
plotMA(res, main="VL_vs_Ctrl", ylim=c(-8,8))
```

>Q. What does the histogram tell you? What are the highest and lowest fold changes (approx) found in our dataset?

There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an ``NA`` p-adj. Let's remove them:

```r
# checking how many genes have 
sum(is.na(res$padj))

# removing the NA padj
res <- res[ ! is.na(res$padj), ]
```

>Q. How many genes were removed?

We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression):

```r
res_sig <- res[ which(res$padj < 0.01), ]
res_sig
```

>Q. How many significant genes do you have?

To see the top 20 most upregulated genes:

```r
top=20
print(as.matrix(res_sig[ order(res_sig$log2FoldChange, decreasing=TRUE),][1:top,]))
```

>Q. Make a note of the genes. Change the ``decreasing ``argument to ``FALSE``, what type of genes do you get? Make also a note of these genes.

It is also important to have a graphical representation of these results. A heatmap of the significantly DE genes can be generated as follows:

```r
# Selecting the rlog-transformed counts of the DE genes
sig2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]

# Calculating the difference of the counts to the mean value
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)

# Plotting
pheatmap(sig2heatmap_Mean, main="VL_vs_Ctrl Significant DE genes (0.01)", annotation_col=annotation_col, annotation_colors=annotation_colors, show_rownames=FALSE)
```

You can of course plot the top 20 most significant genes:

```r
# Selecting the top 20 genes based on adjusted pvalue
res_top <-res_sig[order(res_sig$padj),][1:top,]

# Selecting the rlog-transformed counts of the DE genes
top2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_top),]

# Calculating the difference of the counts to the mean value
top2heatmap_Mean <- top2heatmap - rowMeans(top2heatmap)

# Plotting
pheatmap(top2heatmap_Mean, main="VL_vs_Ctrl Significant DE genes (0.01)", annotation_col=annotation_col, annotation_colors=annotation_colors)
```

It is also possible to plot the counts for individual genes:

```r
plotCounts(dds, gene="ENSG00000178752", intgroup="condition")
```

>Q. Try to plot some other genes

Adding different types of identifiers to our significant genes help us to use web-based tools, especially when they require a specific identifier (different to the ones we have for instance). You could do this directly at ``BioMart``'s webpage, but let's use ``R`` this time! 

```r
# specifying which BioMart database and dataset we want to use
ensembl = useMart("ensembl")
ensembl = useDataset("hsapiens_gene_ensembl",mart = ensembl)

# acquiring the corresponding gene names
getBM(attributes=c("ensembl_gene_id", "external_gene_name"), filters="ensembl_gene_id", values=rownames(res), mart=ensembl) -> symbol
rownames(symbol) <- symbol$ensembl_gene_id
symbol <- symbol[-1]
head(symbol)

# adding the identifiers to our original data
merge(as.data.frame(res), symbol, by="row.names", all.x=TRUE) -> res_ann
head(res_ann)
```
 
[Here](https://bioconductor.org/packages/release/bioc/vignettes/biomaRt/inst/doc/biomaRt.html) you can find more information on how to use the ``biomaRt`` package.


Now let's save our results to a text file. This file will used later on for the the GO and pathway analyses:

```r
write.table(res_ann, file="VL_vs_Ctrl_DE.txt", col.names=TRUE, row.names=TRUE, sep="\t", quote=FALSE, na="NA")
```



