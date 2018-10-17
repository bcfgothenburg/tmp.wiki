### Analysis of next generation sequencing data
<hr>

In this section, you will follow the typical steps in the preprocessing of RNAseq data and interpret the resulting files.
Start by copying the output folder (/home/teacher11/RNASeq/OutPuts/) to your home directory. 

Create links to your home directory to all the files in /home/teacher11/DownSampling/. These are the files that we will use for the quality filtering. 

Create links to your home directory to the AlignmentFiles in RNASeq/Alignments and RNASeq/Alignments_Chromosome21. 

## Sequencing QC 

We will start by looking at the quality of the sequencing data. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/)

Go to the folder OutPuts/Fastqc_BeforeFiltering and merge the reports you find there using multiqc. Open the html report created from multiqc and inspect it. 

>Q. How is the overall quality? What are your thoughts of the failed sequence duplication levels? 

## QC Filtering 

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends,
possible adapters left, etc. [Trim Galore](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control. 

Run Trimgalore on all the downsampled samples. Don't forget to run in paired end mode. Make sure that the output from trimgalore also includes an fastqc report. Merge all the fastqc reports using multiqc. 

>Q. Give me the command on how to run trimGalore for one of your samples. 
>Q. For sample Ctrl1_1_100, how many reads were trimmed? 
 
Have a look at the multiqc file that i prepared for all the trimmed fastq files in OutPuts/Fastqc_AfterFiltering

>Q. What is your thoughts about the new quality?  

## Mapping 

Now that you have made sure that you have a good quality dataset you can continue with the mapping. You need to go for an splice aware aligner that can handle the structure of RNA-seq. One example of a splice aware aligner is [STAR](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) which is the tool we go for here. 

>Q. Give me the command-line for running [STAR](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) where you include the unmapped and chimeric reads within the alignment file. Make sure that the alignment output will be sortedbycoordinates. 

Use [Samtools](http://www.htslib.org/doc/samtools.html) to index the files. You need to have indexes for all your alignmentfiles to use samtools functionalities. 

## Quality Control of the Alignment file using samtools and RseqQC 

Run [Samtools](http://www.htslib.org/doc/samtools.html) flagstat and [Samtools](http://www.htslib.org/doc/samtools.html) idxstat on all alignment files. Then use multiqc to merge the reports. 

>Q. How it the quality? 

## Rseq QC 

[Rseqc](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

>Q. Which script from [Rseqc](http://rseqc.sourceforge.net/) would you use if you wanted to know if you wanted to know if your library was stranded or not?

>Q. Which script would you use from [Rseqc](http://rseqc.sourceforge.net/) if you wanted to know if your samples were fragmented? Please give me the command on how you would run it on your data. To save time i run the program for you, have a look at the file QC_fragmented.pdf. Do you think you have a problem with fragmentation? 

## Working with the bam file 

[Samtools](http://www.htslib.org/doc/samtools.html) is a great tool for working with your alignment file. 

Use samtools view to extract an unmapped read and [blast] (https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome) it towards the nr database. Hint use the flags values which is found in column 2 in the alignment file. You can use [this] (https://broadinstitute.github.io/picard/explain-flags.html) page to decode it. 

>Q. What did you find out about your read? 

Use samtools to grep for read ERR1523948.6246788 in the alignmentfile VL2. What you will see is the both pairs of that read. 

For the first in pair read (remember [this] (https://broadinstitute.github.io/picard/explain-flags.html) page) have a look at the cigar (column 6). 

>Q. M in the cigar means matches, but what do you think N means and why do you think it is much more common to see it in the RNA seq data than in the DNA seq data? 

Next have a look at the second in pair read. 

>Q. Here you can find an S and an M in the cigar string. S stands for softclipping, meaning that the first part of the read is clipped away while the second part of the read mapps perfectly. What might this be an indication of?  

The header of the alignmentfile contains information of present chromosomes but also how the command line for the sample. This can be handy if you don't know how the alignment was created. 

>Q. Give me the commandline for that created the alignment of VL2. 

## Displaying the alignment file in igv 

Load one alignment file into IGV. Make sure that you have the alingment file and the indexed file in the same folder. Then zoom into your favourite gene (Make sure that your gene have some coverage).  

>Q. Is your dataset stranded, stranded reverse or unstranded? 

## Counting

Finally we need to count the data to see how many reads we have at each feature. We are doing this using the program HTseq. Because of the lack of time we will run the program for chromosome 21 only. 
Run Htseq on all samples for chromome 21. You can find the reference gtf  (Homo_sapiens.GRCh37.75.gtf) in teacher11/RNASeq/db/Homo_sapiens.GRCh37.75_chr21.gtf which is a gtf that only contains the annotation for chromsome 21. 

>Q. Which gene has most counts in sample C1? Have a look at this gene for all the samples. Can you say something about the expression for this gene? 

>Q. What is the sum of a sample in the TPM? 



