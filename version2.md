### RNA seq Processing 

As you have already performed the quality filtering and alignment step we are taking on the analysis at the alignment files. 
Just a reminder, a typical workflow for RNA-seq involves quality control, filtering, Alignment and Counting. 

Make links to the files in the folder Alignment (/home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment) which contains the full size alignment files together with the index files.

```
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam Ctrl1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam Ctrl2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam Ctrl3Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam Ctrl4Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam Ctrl5Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam VL1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam VL2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam VL3Aligned.sortedByCoord.out.bam

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam.bai Ctrl1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam.bai Ctrl2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam.bai Ctrl3Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam.bai Ctrl4Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam.bai Ctrl5Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam.bai VL1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam.bai VL2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam.bai VL3Aligned.sortedByCoord.out.bam.bai
```
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam Ctrl1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam Ctrl2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam Ctrl3Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam Ctrl4Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam Ctrl5Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam VL1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam VL2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam VL3Aligned.sortedByCoord.out.bam

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam.bai Ctrl1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam.bai Ctrl2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam.bai Ctrl3Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam.bai Ctrl4Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam.bai Ctrl5Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam.bai VL1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam.bai VL2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam.bai VL3Aligned.sortedByCoord.out.bam.bai`
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam Ctrl1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam Ctrl2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam Ctrl3Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam Ctrl4Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam Ctrl5Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam VL1Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam VL2Aligned.sortedByCoord.out.bam
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam VL3Aligned.sortedByCoord.out.bam

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl1Aligned.sortedByCoord.out.bam.bai Ctrl1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl2Aligned.sortedByCoord.out.bam.bai Ctrl2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl3Aligned.sortedByCoord.out.bam.bai Ctrl3Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl4Aligned.sortedByCoord.out.bam.bai Ctrl4Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/Ctrl5Aligned.sortedByCoord.out.bam.bai Ctrl5Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL1Aligned.sortedByCoord.out.bam.bai VL1Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL2Aligned.sortedByCoord.out.bam.bai VL2Aligned.sortedByCoord.out.bam.bai
ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment/VL3Aligned.sortedByCoord.out.bam.bai VL3Aligned.sortedByCoord.out.bam.bai

create links to the databases files 

ln -s /home/teacher11/Analysis_of_NGS_data_RNA_seq/db/hg19_RefSeq.bed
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

>Q. Which samples has the largest amount of total reads? How many reads? 

>Q. Do you think the people involved in the study are male or female? 

## Alignment QC using RseqC 

[Rseqc](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

>Q. Run the script infer_experiment.py on one of the alignments (You can find it in the script folder). You can use the following reference bed file (/home/teacher11/Analysis_of_NGS_data_RNA_seq/db/hg19_RefSeq.bed). What did you find out about the experiment? 

>Q. Which script would you use from [Rseqc](http://rseqc.sourceforge.net/) if you wanted to know if your samples were fragmented? Please give me the command on how you would run it on your data. To save time i run the program for you, have a look at the file geneBodyCoverage.curves.pdf (/home/teacher11/Analysis_of_NGS_data_RNA_seq/geneBodyCoverage.curves.pdf). Do you think we have a problem with fragmentation? 

## Working with the bam file

Use [Samtools view](http://www.htslib.org/doc/samtools.html) to extract an unmapped read from the alignment file VL2 and [blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome) it towards the nr database. Hint use the flags values which is found in column 2 in the alignment file. You can use [this](https://broadinstitute.github.io/picard/explain-flags.html) page to decode it. 

>Q. What did you find out about your read? 

Use [Samtools](http://www.htslib.org/doc/samtools.html) to grep for read ERR1523948.6246788 in the alignmentfile VL2. What you will see is the both pairs of that read. 

For the first in pair read (rember [this](https://broadinstitute.github.io/picard/explain-flags.html) page) have a look at the cigar (column 6). 

>Q. M in the cigar means matches, but what do you think N means and why do you think it is much more common to see it in the RNA seq data than in the DNA seq data? 

Next have a look at the second in pair read. 

>Q. Here you can find an S and an M in the cigar string. S stands for softclipping, meaning that the first part of the read is clipped away while the second part of the read mapps perfectly. What might this be an indication of?  

The header of the alignmentfile contains information of present chromosomes but also how the command line for the sample was run. This can be handy if you don't know how the alignment was created. Use samtools to view the header. 

>Q. Give me the commandline that created the alignment of VL2. 

## IGV 

Load one alignment file into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alingment file and the indexed file in the same folder. Then zoom into your favourite gene (Make sure that your gene have some coverage).  

>Q. Is your dataset stranded, stranded reverse or unstranded?

## Counting

Next step is to count the amount of reads aligned towards the genes in the reference genome. To save time we only focus on chromosome 21. 

There are multiple tools to extract the gene counts, we focus on [HTseq](https://htseq.readthedocs.io/en/release_0.10.0/) here 

Use Htseq-count to count amount of reads mapped to genes to chromsome 21 for all your samples. You can find the reference gtf  (Homo_sapiens.GRCh37.75.gtf) in /home/teacher11/Analysis_of_NGS_data_RNA_seq/db/Homo_sapiens.GRCh37.75_chr21.gtf. 

OBS! Htseq in rudy is of an old version. Therefore the program won't handle bamfile. Pipe from samtools view into htseq-count to avoid this problem. 

>Q. Which gene has most counts in sample C1? Have a look at this gene for all the samples. Can you say something about the expression for this gene? 

Have a look at the 5 last rows in the count files. 

>Q. What information does these rows give you? 

Remove the 5 last rows for all the count files. Then merge the new count files using the python script Merge_CountTables.py. The script will output a file called MergedTable.txt. Have a look at it. 
 
## Normalization 

You cannot say anything of the expression by only using the counts as they are not normalized. You need to normalize your samples in a manner so the seuqeuncing depth is taken into account. There are multiple ways of doing this, I will show you how to calculate TMP and RPKMS. Deseq2 which is the program we will use for looking at the differential expression use another way using size factors, but more about this later. 

Taken from [this](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) page you are calculating **RPKMS** by: 

1. Count up the total reads in a sample and divide that number by 1,000,000 – this is our “per million” scaling factor.
2. Divide the read counts by the “per million” scaling factor. This normalizes for sequencing depth, giving you reads per million (RPM)
3. Divide the RPM values by the length of the gene, in kilobases. This gives you RPKM.

**TPMS** are calculated by: 

1. Divide the read counts by the length of each gene in kilobases. This gives you reads per kilobase (RPK).
2. Count up all the RPK values in a sample and divide this number by 1,000,000. This is your “per million” scaling factor.
3. Divide the RPK values by the “per million” scaling factor. This gives you TPM.

>Q. Which normalization method is preferable when comparing samples between different experiments? 

Calculate the TPMs using the script calcTPMS_Human_GRCH37.R for the output from Merge_CountTables.py. 

>Q. Have a look at tpms for the gene with the highest read counts for C1. Can you say something about the expression now? 

>Q. What is the sum of a sample in the TPM?




