### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

# Detection of somatic mutations in tumor samples

This practical is based on NBIS' expert [Malin Larsson's material](https://scilifelab.github.io/courses/ngsgu/cancergenomics/1710/labs/cancer_exercise) 

**The purpose of this exercise for you to become familiar with the workflow used to analyze somatic mutations in cancer data.**

>A complete analysis of the genomic aberrations in a tumor sample would include analysis of somatic single nucleotide variants (SNVs), structural variants (SVs) and copy number variants (CNVs). Your task for today is to identify the somatic mutations that have occurred during the development of tumor cells.
 <br><br>Write a report where you shortly describe the different steps taken to identify the mutations, include details you may consider important. At the end of the report, list your candidate genes and outline how you ended up with such list. (REWRITE)

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report


## The Data

Our data involves whole genome sequencing data from two cancer cell lines (HCC1143 and HCC1954) and cell lines derived from normal tissue from the same donors. The data is part of a publicly available data set that has been used for benchmarking mutation detection algorithms (http://www.nature.com/nmeth/journal/v12/n7/full/nmeth.3407.html). Both cancer cell line samples originated from ductal carcinoma of the breast, while the corresponding normal samples are from blood from the same individuals.


| Samples   | 
| --------- | 
| HCC1143.tumor    | 
| HCC1954.tumor    | 
| HCC1143.normal   | 
| HCC1954.normal   | 

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@remote_server
```

Set the environment by adding the following paths to your ``.bashrc`` (located in your home directory). You can open the file with any word editor and copy/paste the paths.:

```
PICARD_HOME=/home/erik/bin/picard-tools-1.65
GATK_HOME=/home/marcela/bin/GATK
MUTECT_HOME=/home/marcela/bin
MUTECT_JAVA=/home/babak/bin/MCR_8.0/sys/java/jre/glnxa64/jre/bin/java
ANNOVAR_HOME=/home/teacher2/cancer_genomics/annovar
bundle=/home/teacher2/cancer_genomics/bundle
data=/home/teacher2/cancer_genomics/data
scripts_dir=/home/teacher2/cancer_genomics/scripts
```

When you have modified your ``.bashrc`` file, reload it with this command (this neads to be done in every open terminal window):

```
source .bashrc
```
   
Create a working directory for today's exercise and go there:

```
mkdir cancer_dir
cd cancer_dir
```

Create symbolic links to data files, we don't want to have multiple copies of the data:

```
ln -s $data/chr17/HCC1143.normal.bam HCC1143.normal.bam
ln -s $data/chr17/HCC1143.tumor.bam HCC1143.tumor.bam
ln -s $data/chr17/HCC1954.normal.bam HCC1954.normal.bam
ln -s $data/chr17/HCC1954.tumor.bam HCC1954.tumor.bam
```

List the content of your canced_dir and inspect what you have there before continuing.


***
### Next: [CG: QC, filtering and mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Modified by Marcela Dávila, 2019._


## Alignment preprocessing

Your analysis will be limited to a small region of ``chromosome 17`` (17:1000000-9000000), simply because the entire genome would take days to analyze and the important thing is that you learn how to use the algorithms.
You will start with ``bam`` files that were generated according to GATK’s best practice for variant discovery (tumor and normal .bam files were generated separately).

Start by running through the analysis for one of the samples, and save all commands to a text file. If you have time you can analyze the second sample as well in the end of the exercise (it will be faster this time since you have saved all commands).

### AddOrReplaceReadGroups

Use ``picard tools`` to update the readgroup information in the tumor and normal bam files. ``Picard`` is a java program and ``AddOrReplaceReadGroups`` is started like this:

```
java -jar $PICARD_HOME/AddOrReplaceReadGroups.jar
```

When you start the program without input parameters as above, you will be provided with a help page that describes how to use the program and which parameter options that are available.

Run ``AddOrReplaceReadGroups`` for the tumor and the normal bam files separately, and specify the parameter options listed below (please replace “sampleid” with “HCC1143” or “HCC1954”, and “normal with “tumor” as appropriate). It is a good practice to give the output file a name that shows how it was created, for example adding “RG” to the original file name.

```
java -jar $PICARD_HOME/AddOrReplaceReadGroups.jar INPUT=sampleid.normal.bam OUTPUT=sampleid.normal.RG.bam RGID=sampleid.normal RGLB=sampleid.normal RGPU=sampleid.normal RGSM=sampleid.normal RGPL=ILLUMINA SORT_ORDER=coordinate CREATE_INDEX=True
```

### Realign Indels

Now you should use ``GATK`` to realign the tumor and normal ``bam`` files simultaneously around potential insertions and deletions in the genome (indels). Firstly, you should identify suspicious intervals that are likely in need of  realignment using the method ``RealignerTargetCreator``. Secondly, you should perform local realignment over those intervals using the method ``IndelRealigner``.

To get instructions on how to use any ``GATK`` method, type:

```
java -jar $GATK_HOME/GenomeAnalysisTK.jar -T METHOD --help
```
Run ``RealignerTargetCreator`` with the following options:

```
java -jar $GATK_HOME/GenomeAnalysisTK.jar -T RealignerTargetCreator \
   -R $bundle/human_g1k_v37.fasta \
   -L 17:1000000-9000000 -I sampleid.normal.RG.bam \
   -I sampleid.tumor.RG.bam \
   -known $bundle/1000G_phase1.indels.b37.vcf \
   -known $bundle/Mills_and_1000G_gold_standard.indels.b37.vcf \
   -o sampleid.intervals
```

Where:

* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``
* ``sampleid.normal.RG.bam`` and ``sampleid.tumor.RG.bam`` are the normal and tumor .bam files generated in the AddOrReplaceReadgroups step above.
* ``sampleid.intervals`` is the output of ``RealignerTargetCreator``, containing coordinates of the suspicious regions that should be realigned.

Then run ``IndelRealigner`` with the following options:

```
java -jar $GATK_HOME/GenomeAnalysisTK.jar -T IndelRealigner \
   -R $bundle/human_g1k_v37.fasta \
   -I sampleid.normal.RG.bam \
   -I sampleid.tumor.RG.bam \
   -targetIntervals sampleid.intervals \
   -known $bundle/1000G_phase1.indels.b37.vcf \
   -known $bundle/Mills_and_1000G_gold_standard.indels.b37.vcf \
   -nWayOut ".realignedtogether.bam"
```

Where: 
* ``sampleid” should be replaced with ``HCC1143`` or ``HCC1954``
* ``sampleid.normal.RG.bam`` and ``sampleid.tumor.RG.bam`` are the normal and tumor ``bam`` files generated in the ``AddOrReplaceReadgroups`` step above. ``sampleid.intervals`` is the interval file generated by ``RealignerTargetCreator`` above.
* ``-nWayOut`` means that the reads in the different input files will be written to separate output files, with file names reflecting the input file names but with the extentions ``.realignedtogether.bam``

### Next: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._

### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Detect single nucleotide variants with MuTect

``MuTect`` is distributed as a jar file just like ``Picard`` and ``GATK``. To get help and learn about input options, type:

```
$MUTECT_JAVA -jar $MUTECT_HOME/muTect-1.1.4.jar -help
```
You should run ``MuTect`` with the following options, and use ``nohup`` to run it in the background:

```
nohup $MUTECT_JAVA -jar $MUTECT_HOME/muTect-1.1.4.jar \
   --analysis_type MuTect \
   --reference_sequence $bundle/human_g1k_v37.fasta \
   --cosmic $bundle/b37_cosmic_v54_120711.vcf \
   --dbsnp $bundle/dbsnp_138.b37.vcf \
   --intervals 17:1000000-9000000 \
   --input_file:normal sampleid.normal.RG.realignedtogether.bam \
   --input_file:tumor sampleid.tumor.RG.realignedtogether.bam \
   --out sampleid.mutect.out \
   --vcf sampleid.mutect.vcf &
```

Where:

* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``
* ``sampleid.normal.RG.realignedtogether.bam`` and ``sampleid.normal.RG.realignedtogether.bam`` are the output files of ``IndelRealigned`` above.
* Note that we are using a specific installation of Java for the MuTect call! (Not sure to use)

The output file ``sampleid.mutect.vcf`` will contain all potential SNVs in vcf format.

The output file ``sampleid.mutect.out`` will contain the complete statistics for all potential SNVs detected with ``MuTect``. The different columns of the file are described in this link: http://gatkforums.broadinstitute.org/discussion/4231/what-is-the-output-of-mutect-and-how-should-i-interpret-it

Look at the ``MuTect`` output in ``vcf`` format. Remember that a vcf file contains meta information in lines starting with ``##``, a header line starting with ``#CHROM``, and data lines containing the genetic variants. A detailed description of the VCF format can be found here: http://samtools.github.io/hts-specs/VCFv4.2.pdf

>Q1. What columns do the header line of your ``sampleid.mutect.vcf`` file contain?

>Q2. What is the format of the genotype fields in your ``sampleid.mutect.vcf`` file?

>Q3. Where in the ``sampleid.mutect.vcf`` file can you find information about the number of reads supporting each allele of specific SNV in a specific sample?

### Filter the detected mutations

The ``raw mutect calls`` need to be filtered to remove false positives such as likely sequencing errors, and the germline variants of the sample. ``MuTect`` includes a post-detection filtering step that classifies the detected variants into “likely somatic” or “likely false positives”. 

Extract the likely somatic variants from ``MuTect`` calls, save them in a file (``sampleid.mutect.somatic.vcf``) and answer the following:

>Q4. How many unfiltered SNVs were detected by MuTect1?

>Q5. How many lines of metadata the ``sampleid.mutect.vcf`` file contains (including the header line). Hint: Metadata lines that starts with “#”.

>Q6. How many of the SNVs in the ``sampleid.mutect.vcf`` were judged to be somatic by MuTects’s post detection filter?

***
### Next: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._
### Course: Analysis of next generation sequencing data (F19H0079)
<hr>
***

## Visualization

You should now use ``IGV`` to visualize a few of the somatic mutations. To make the visualization in IGV faster, please copy the data files to your local computer and run IGV there. From your a terminal in your local computer, use ``scp <origin> <destination>``, for the following files:

* sampleid.mutect.somatic.vcf .
* sampleid.normal.RG.realignedtogether.bam .
* sampleid.normal.RG.realignedtogether.bai .
* sampleid.tumor.RG.realignedtogether.bam .
* sampleid.tumor.RG.realignedtogether.bai .

Open the ``vcf`` file and the tumor and normal ``bam`` files in your local IGV. 

Zoom in and look at the region on Chromosome 17 that we have data for. This can be done by pasting ``17:1000000-9000000`` into the IGV search window and press ``Go``.

Browse around and zoom into one or a few of the somatic mutations. By hoovering the mouse over a mutation you can see the number of alternative alleles in the normal and tumor samples respectively (this is done by hoovering on the row that corresponds to the sampleid.normal and sampleid.tumor respectively). Note down one mutated position and look at the corresponding mutation in the vcf file using this command:

```
grep 'position' sampleid.mutect.somatic.vcf
```

Try to find a mutation that has an even ditribution of alternatve and reference alleles in the tumor sample. Zoom in on this position until you are at base-resolution so that you can see which reads contain the alternative- and reference alleles.

ADD SOMETHING HERE? OR WE JUST FIND THE MUTATION AND ...


***
### Next: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._
### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Annotation of somatic SNVs using Annovar

Use the tool ``Annovar`` to link the somatic variants detected in your sample to genes in the ``refGene`` database, mutations in the ``Cosmic70`` database and mutations in the ``Exac03`` database. ``Annovar`` is distributed as a set of perl script and data files. You should use the script ``table_annovar.pl`` to annotate your data with information from refGene, Cosmic70 and exac03 in one command. If you start the script without input parameters like this:

```
$ANNOVAR_HOME/table_annovar.pl 
```

you will be provided with help on how to use the script. Please use the following command to annotate your filtered vcf file:

```
$ANNOVAR_HOME/table_annovar.pl -buildver hg19 \
   -out sampleid \
   -protocol refGene,exac03,cosmic70 \
   -operation g,f,f \
   -nastring . \
   -vcfinput sampleid.mutect.somatic.vcf $ANNOVAR_HOME/humandb/
```

Where:

* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``
* The path to ``$ANNOVAR_HOME/humandb/`` should be provided in the end of the command since that directory contains all data files used for annotation.

>Q7. How many of filtered somatic variants in your samples are located in exons?

>Q8. How many of the filtered somatic variants are present in the Exac03 database?

>Q9. How many of the filtered somatic variants are present in the Cosmic70 database?

>Q10. Is any of the filtered somatic variant present in both the Cosmic70 and Exac03 databases?

>Q11. Both samples “HCC1143” and “HCC1954” should have somatic mutations in exons of the TP53 gene. Does the TP53 mutation alter the aminoaccid sequence of the protein?

>Q12. How many reads of the TP53 mutations supports the alternative and reference alleles respectively in your sample? Please visualize this by looking at the mutation in IGV.

>Q13. Based on the allele frequencies of the TP53 mutations, what fraction of the cells in the tumor sample appear to have this mutation?


Now, let's look at the effect of normal contamination


***
### Next: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._
### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Tumor normal contamination

In this part of the exercise you will work with data that was analyzed through the same pipeline as our mock example, but for the entire genome. 

The same samples (``HCC1143`` and ``HCC1954``) have been analyzed, but in addition to the normal and the tumor we have included four known mixtures of normal and tumor DNA. All 6 samples are present in the same ``vcf`` files.

### Data

Create symbolic links to the filtered somatic mutations and the filtered somatic mutations annotated with ``Annovar`` input files:

```
ln -s $data/wgs/HCC1143.final.vcf  HCC1143.final.vcf
ln -s $data/wgs/HCC1954.final.vcf HCC1954.final.vcf
ln -s $data/wgs/HCC1143.avinput.variant_function HCC1143.avinput.variant_function
ln -s $data/wgs/HCC1143.avinput.exonic_variant_function HCC1143.avinput.exonic_variant_function
ln -s $data/wgs/HCC1954.avinput.variant_function HCC1954.avinput.variant_function
ln -s $data/wgs/HCC1954.avinput.exonic_variant_function HCC1954.avinput.exonic_variant_function
```

The names of the samples in the ``vcf`` files reflect the fraction of normal and tumor DNA in the samples. Check the sample names by looking in the header line of the ``final.vcf`` file

>Q14. How many likely somatic mutations were detected in the two tumor genomes (HCC1143 and HCC1954)?

>Q15. How many of these were located in exons?

Now let's look at the distribution of alternative allele frequencies over all detected mutations, and see how it is affected by normal contamination in the tumor sample. In this situation, the alternative allele frequency is defined as:

```
alt allele frequency = (number of reads supporting the alternative allele)/(number of reads supporting the reference allele)
```

Use the python script ``vcf2freq.py`` available in ``$scripts_dir`` to plot the distribution of alternative allele frequencies for all mutations in the six samples. The script generates a ``pdf`` file with plots of alternative allele frequency distributions for all samples in the input ``vcf``, both in the form of box plots and as histograms. ``vcf2freq.py`` is started like this:

```
$scripts_dir/vcf2freq.py sampleid.final.vcf out
```

Where:
* ``sampleid`` is ``HCC1143`` or ``HCC1954`` and 
* ``out`` is the root name of the output .pdf file.

>Q16. What are the median allele frequencies (approximately) in the different subsamples?

>Q17. Why do you think that the median alternative allele frequency in the undiluted tumor sample (sampleid_tumor) is lower than 0.5? There are multiple possible answers, but please discuss possible scenarios.

>Q18. Do the distributions of alternative allele frequencies in the different samples fit with the proportions of tumor and normal DNA in the samples?






***
### Next: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._

