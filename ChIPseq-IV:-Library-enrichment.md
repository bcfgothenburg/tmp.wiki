Now we can inspect the enrichment in the libraries (cumulative enrichment) 
and assess the overall signal similarities between libraries (correlation).

##Library enrichment (deepTools)

[deepTools](https://deeptools.github.io/) is yet another suite of tools for the visualization, 
quality control and normalization of data from deep-sequencing DNA sequencing experiments. To compute the enrichment, we use ``plotFingerprint``:: 

```
python plotFingerprint \
   --bamfiles Forebrain_ctrl.rmdup.wo_black.sort.bam Forebrain_1.rmdup.wo_black.sort.bam Forebrain_2.rmdup.wo_black.sort.bam \
   --extendReads 110 \
   --binSize=10000 \
   --plotFile Forebrain.rmdup.wo_black.fingerprint.pdf \
   --labels Forebrain_ctrl Forebrain_1 Fo_2 \
   --plotTitle Forebrain.rmdup.wo_black
```

Inspect the enrichment plots (``*fingerprint.pdf``). [Here](https://github.com/fidelram/deepTools/wiki/QC#bamFingerprint) you can find some help to interpret the graphs

>Q. Can you tell which samples are ChIP and which are input? Are the cumulative enrichment plots in agreement with the cross-correlation metrics computed earlier?

##Sample correlation (deepTools)

In this method the genome is divided into bins of specified size 
and reads mapped to each bin are counted; 
the resulting signal profiles are used to cluster libraries to identify groups of similar signal profile. For this we use``multiBamSummary `` and ``plotCorrelation`` from [deepTools](https://deeptools.github.io/):

```
python multiBamSummary bins \
   --bamfiles Forebrain_1.rmdup.wo_black.sort.bam Forebrain_2.rmdup.wo_black.sort.bam Forebrain_ctrl.rmdup.wo_black.sort.bam Heart_1.rmdup.wo_black.sort.bam Heart_2.rmdup.wo_black.sort.bam Heart_ctrl.rmdup.wo_black.sort.bam Hindbrain_1.rmdup.wo_black.sort.bam Hindbrain_2.rmdup.wo_black.sort.bam Hindbrain_ctrl.rmdup.wo_black.sort.bam Intestine_1.rmdup.wo_black.sort.bam Intestine_2.rmdup.wo_black.sort.bam Intestine_ctrl.rmdup.wo_black.sort.bam Kidney_1.rmdup.wo_black.sort.bam Kidney_2.rmdup.wo_black.sort.bam Kidney_ctrl.rmdup.wo_black.sort.bam Liver_1.rmdup.wo_black.sort.bam Liver_2.rmdup.wo_black.sort.bam Liver_ctrl.rmdup.wo_black.sort.bam Lung_1.rmdup.wo_black.sort.bam Lung_2.rmdup.wo_black.sort.bam Lung_ctrl.rmdup.wo_black.sort.bam Midbrain_1.rmdup.wo_black.sort.bam Midbrain_2.rmdup.wo_black.sort.bam Midbrain_ctrl.rmdup.wo_black.sort.bam 	Stomach_1.rmdup.wo_black.sort.bam Stomach_2.rmdup.sort.wo_black.bam Stomach_ctrl.rmdup.wo_black.sort.bam \
   --outFileName all_CTCF.npz \
   --extendReads=110 \
   --labels Forebrain_1 Forebrain_2 Forebrain_ctrl Heart_1 Heart_2 Heart_ctrl Hindbrain_1 Hindbrain_2 Hindbrain_ctrl Intestine_1 Intestine_2 Intestine_ctrl Kidney_1 Kidney_2 Kidney_ctrl Liver_1 Liver_2 Liver_ctrl Lung_1 Lung_2 Lung_ctrl Midbrain_1 Midbrain_2 Midbrain_ctrl Stomach_1 Stomach_2 Stomach_ctrl 

python plotCorrelation \
   --corData all_CTCF.npz \
   --plotFile all_CTCF.correlation_bin.pdf \
   --outFileCorMatrix all_CTCF.correlation_bin_matrix.txt \
   --whatToPlot heatmap \
   --corMethod spearman
```

Have a look at ``all_CTCF.correlation_bin.pdf``

>Q. Describe the clustering of the samples**


##Coverage distribution over reference points (deepTools)


We can also inspect the distribution of the reads within specific regions, such as around the transcription start sites (TSS). 
First we use ``bamCompare`` to calculate the normalized coverage of our samples, and then we use ``computeMatrix`` followed by 
``plotHeatmap`` to visualize the coverage distribution::

```
bamCompare -b1 Forebrain_1.rmdup.wo_black.bam -b2 Forebrain_ctrl.rmdup.wo_black.bam -o Forebrain_1.rmdup.wo_black.bw --normalizeTo1x

computeMatrix  reference-point -S Forebrain_1.rmdup.wo_black.bw -R TSS_mm10_refseq.txt -b 2000 -a 2000 --outFileName \
	Forebrain_1.rmdup.wo_black.TSS.dat --referencePoint=TSS --sortRegions=descend --sortUsing=mean

python plotHeatmap --matrixFile Forebrain_1.rmdup.wo_black.TSS.dat --outFileName Forebrain_1.rmdup.wo_black.TSS.pdf --sortRegions descend --sortUsing mean
```


>Q.
	
***
###Next: [ChIPseq V: Peak calling] (https://github.com/bcfgothenburg/tmp/wiki/ChIPseq-V:-Peak-calling)
###Previous: [ChPseq II: Alignment preprocessing] (https://github.com/bcfgothenburg/tmp/wiki/ChIPseq-III:-Alignment-preprocessing)

