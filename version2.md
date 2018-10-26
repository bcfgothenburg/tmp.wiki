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

Remember use a loop to run a command on multiple samples. See below how you can do it for the flagstat command. Try this for the idxstat command as well. 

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

Next have a look at the second in pair read. Here you can find an S and an M in the cigar string. S stands for softclipping, meaning that the first part of the read is clipped away while the second part of the read mapps perfectly. This might be indication of many thing, there might be a drop in the sequencing quality, problem in the alignment but also there might be a clue about fusions (one part of the rna being inserted somewhere else in the genome). Have this in mind when we are going to the following section about IGV. 

## IGV 

Load one alignment file into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alingment file and the indexed file in the same folder. Then zoom into your favourite gene (Make sure that your gene have some coverage).  

>Q. Use IGV to see view if your alignment is stranded or not. Does igv support what you found using the infer_experiment.py script? 

Remeber that we talked about softclipping in the section below? Go to preferences to only view the sofclipped reads. 

>Q. Can you find any regions with a large depth of softclipped reads? 

## Counting

Next step is to count the amount of reads aligned towards the genes in the reference genome. To save time we only focus on chromosome 21. 

First extract all the reads that mapps towards chromsome 21 for one sample of your choosing save them to an samfile. 

There are multiple tools to extract the gene counts, here we are focusing on [HTseq](https://htseq.readthedocs.io/en/release_0.10.0/). 

Use Htseq-count to count amount of reads mapped to genes to chromsome 21 for your sam file that you created. Use the reference gtf file that you created a link towards in the beginning of the tasks (Homo_sapiens.GRCh37.75_chr21.gtf). An gtf file is a file containing the feature coordinates in the reference genome.  

Obs! Please ignore the warnings from htseq that tells you about missing pairs. This is because you only extracted reads towards chromosome 21. The missing pairs are mapping towards other chromsomes. 

>Q. How many genes do you have in the count file that have no expression? 
 
>Q. Which gene have the highest amount of count? 

Have a look at end of the count file. Here is statistics about the alignment and how many reads that were mapping towards annotated features. Always have a look at these last rows when you have the output from htseq but before you start running the statistical analysis remove them so these numbers won't affect the following steps. 

Deseq2 wants a count matrix as input meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. Go to the count folder and merge all the count files using the command paste (paste merges all count tables, before using paste you need to know that the gene tables are in the same order and contains the same amount of data). 

The next steps is to analyse the data in DEseq2. To learn to process paired data and time series data we choose two different datasets. But when you are done with DEseq2 statistical analysis part you can can come back here and analyse the leishmania dataset if you are curious. This is totally optional. You dont have to hand in anything for this optional part. 

## Optional Statistical Analysis Leishmania 






