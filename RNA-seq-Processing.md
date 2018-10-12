### Analysis of next generation sequencing data
<hr>

In this section, you will follow the typical steps in the preprocessing of RNAseq data and interpret the resulting files.

## Sequencing QC 

We will start by looking at the quality of the sequencing data. [FastQC] 
(http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics of sequencing data. Since we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/)

Run Fastqc on all samples, then Merge the reports using multiqc. Open the html report created from multiqc and inspect it. 

>Q. How is the overall quality? What are your thoughts of the failed sequence duplication levels? 

## Fastq Screen 

## QC Filtering 

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends,
possible adapters left, etc. [Trim Galore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control. 

>Q. Give me the command on how to run trimGalore for your samples, make sure that you output a fastqc report for each samples. 

Have a look at the quality of the trimmed reads using the mutiqc report. 

>Q. How many reads were trimmed? If you didn't use the Universal Illumina adapter, how would you specify your adapter in the command line above? _Hint: Look in the manual page for TrimGalore!

## Mapping 

Now that you have made sure that you have a good quality filtered dataset to continue with you can continue with the mapping. You need to go for an splice aware aligner that can handle the structure of RNA-seq. 

>Q. Give me the command-line for running STAR where you include the unmapped and chimeric reads within the alignment file. Make sure that the alignment is sortedbycoordinates. 

Use samtools to index the files. You need to have an index for your alignmentfile to use samtools functionalities. 

## Displaying the alignment file 

Samtools is a great tool for working with your alignment file. Create an index for the alignment file of VL3 

Use samtools view to extract an unmapped read and [blast] (https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome) it towards the nr database.

>Q. What did you find out about your read? 
  


## Parasite search

Next step is to have a look at the reads belonging to Leihimania infantum parasite. We do this by extracting the unmapped reads from the human alignment. Then using these reads that we know does not belong to human and realign it towards the parasite reference genome. Due to lack of time we will ony use the first read in pairs and treat the sample as single end. 

The Leihimania genome was dowloaded from this page together with the reference annotations.  
https://www.ncbi.nlm.nih.gov/genome/?term=txid5671[orgn]

From the human alignmentfile extract the unmapped first in pair reads and convert the unmapped reads to a fastq file. 

Tips, you can use samtools view with the proper flag for extracting the reads and awk to create the fastq file.  

for i in *bam; do samtools view -f 68 $i | awk '{print "@"$1"\n"$10"\n+\n"$11}' > ${i%.bam}.fastq; done

>Q. How many unmapped sequences for the first in pair are there for sample VL1?

To save time the alignments have already been done using the command below. 

```
STAR --runMode genomeGenerate --genomeDir STAR_2.5.2b_Leishmania_infantum_JPCM5/ --genomeFastaFiles GCF_000002875.2_ASM287v2_genomic.fna --sjdbGTFfile GCF_000002875.2_ASM287v2_genomic.gff 
...
STAR --runThreadN 16 --genomeDir STAR_2.5.2b_Leishmania_infantum_JPCM5/ --readFilesIn VL1Aligned.sortedByCoord.out.fastq --outFileNamePrefix VL1Aligned.sortedByCoord.out.fastq_Leishmania_infantum_JPCM5 --outSAMtype BAM SortedByCoordinate --sjdbGTFfile GCF_000002875.2_ASM287v2_genomic.gff 
```

