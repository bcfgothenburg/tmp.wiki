Preprocessing of the initial alignment is an important step to assure the quality of our analysis. For ChIP-seq data, we need to:

* Remove duplicates ([picard tools](https://broadinstitute.github.io/picard/command-line-overview.html))

* Remove regions that produce artifact signal such as such as centromeres, telomeres and satellite repeats (aka [blacklists](https://sites.google.com/site/anshulkundaje/projects/blacklists) using
   ``bamutils`` from [NGSUtils](http://ngsutils.org/),  a suite of software tools for working with next-generation sequencing datasets)

 * Sort, index and create some stats of final files ([samtools](http://samtools.sourceforge.net/))


The CMDs for these steps are::

```
picard MarkDuplicates \
   I=Forebrain_1.bam \
   O=Forebrain_1.rmdup.bam \
   M=Forebrain_1.rmdup.txt \
   VALIDATION_STRINGENCY=LENIENT 
   \REMOVE_DUPLICATES=true

bamutils filter Forebrain_1.rmdup.bam \
   Forebrain_1.rmdup.wo_black.bam \
   -excludebed wgEncodeDacMapabilityConsensusExcludable.bed \
   nostrand

samtools sort -o Forebrain_1.rmdup.wo_black.sort.bam Forebrain_1.rmdup.wo_black.bam 
samtools index Forebrain_1.rmdup.wo_black.sort.bam 
samtools flagstat Forebrain_1.rmdup.wo_black.sort.bam > Forebrain_1.rmdup.wo_black.sort.flagstat
samtools idxstats Forebrain_1.rmdup.wo_black.sort.bam > Forebrain_1.rmdup.wo_black.sort.idxstats
multiqc .
```

Open ``multiqc_report_mkdup_bam.html`` and compare it with the report from the raw data

>Q. Do you see any differences? How many duplicates are filtered out? Were there many reads removed due to the blacklisted regions?

***
###Next: [ChIPseq IV: Library enrichment] (https://github.com/bcfgothenburg/tmp/wiki/ChIPseq-IV:-Library-enrichment)
###Previous: [ChPseq II: Experiment and sequencing QC] (https://github.com/bcfgothenburg/Courses/wiki/ChIPseq-II:-Experiment-and-sequencing-QC)


