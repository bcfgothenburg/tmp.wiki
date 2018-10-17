### RNA seq Processing 

As you have already performed the quality filtering and alignment step we are taking on the analysis at the alignment files. 
Just a reminder, a typical workflow for RNA-seq involves quality control, filtering, Alignment and Counting. 

Make links to the entire alignment files and the 21 chromosome Alignment files. 

## Alignment QC Samtools

[Samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statisics. Use [samtools](http://www.htslib.org/doc/samtools.html) to create flagstat files and index files for all samples for the entire alignment files. Merge the reports using multiqc. Have a look at the multiqc output 

>Q. Which samples has the largest amount of total reads? How many reads? 

>Q. Do you think the people involved in the study are male or female? 

## Alignment QC using RseqC 

[Rseqc](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

>Q. Which script from [Rseqc](http://rseqc.sourceforge.net/) would you use if you wanted to know if you wanted to know if your library was stranded or not?

>Q. Which script would you use from [Rseqc](http://rseqc.sourceforge.net/) if you wanted to know if your samples were fragmented? Please give me the command on how you would run it on your data. To save time i run the program for you, have a look at the file QC_fragmented.pdf. Do you think you have a problem with fragmentation? 

## Working with the bam file

Use samtools view to extract an unmapped read from the alignment file VL2 and [blast] (https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome) it towards the nr database. Hint use the flags values which is found in column 2 in the alignment file. You can use [this] (https://broadinstitute.github.io/picard/explain-flags.html) page to decode it. 
