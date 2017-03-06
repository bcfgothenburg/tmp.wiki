Now that we know we have a good ChIP-Seq experiment. The next step is to identify binding sites.

##Peak calling (MACS2, bedops)

[MACS](https://github.com/taoliu/MACS) is one of many algorithms that identifies transcript binding sites. It manages regular peak calling 
(transcript signals for example) as well as broad peak calling (like histone modifications).

There are 2 trends on peak calling, one pools the different replicates and calls the peaks; and the second calls the peaks in each replicate and then
the focus is on common called peaks. Which one is better? 

Let's first call the peaks in the pooled approach:

```
macs2 callpeak \
   -c Forebrain_ctrl.rmdup.wo_black.bam \
   -t Forebrain_1.rmdup.wo_black.bam Forebrain_2.rmdup.wo_black.bam \
   -f BAM \
   -g hs \
   -n Forebrain.pooled.macs2 \
   -q 0.01
```

There are different files generated, among them an excel table, have a look (``*macs2_peaks.xls``) and familiarize with the information displayed.

Make a note of the number of peaks called.

Now, let's call the peaks for each replicate:

```
macs2 callpeak \
   -c Forebrain_ctrl.rmdup.wo_black.bam \
   -t Forebrain_1.rmdup.wo_black.bam \
   -f BAM \
   -g hs \
   -n Forebrain_1.macs2 \
   -q 0.01

macs2 callpeak \
   -c Forebrain_ctrl.rmdup.wo_black.bam \
   -t Forebrain_2.rmdup.wo_black.bam \
   -f BAM \
   -g hs \
   -n Forebrain_2.macs2 \
   -q 0.01
```

And then we get the regions shared between replicates.For this we will be using [bedops](http://bedops.readthedocs.io/en/latest/index.html), another open source toolkit for analysis and 
management of genomic data:

```
bedops --intersect \
   Forebrain_1.macs2_peaks.narrowPeak Forebrain_2.macs2_peaks.narrowPeak \
   > Forebrain.macs2_peaks.narrowPeak.intersect.bed
```
	
Open the merged file (``*macs2_peaks.narrowPeak.intersected.bed``). 

Make a note of the number of peaks called.

>Q. Compare the amount of peaks called from both approaches? Which one would be the best method to use? Why?


##Peak QC (deepTools)

For the rest of the analysis we will use the individual peak calls.

It is important to assess similarity of binding profiles between samples, but now based on the regions identified as binding sites.

First we identify all the peak positions across tissues:

```
bedops --merge \
   Forebrain.macs2_peaks.narrowPeak.intersect.bed Intestine.macs2_peaks.narrowPeak.intersect.bed Lung.macs2_peaks.narrowPeak.intersect.bed Heart.macs2_peaks.narrowPeak.intersect.bed Kidney.macs2_peaks.narrowPeak.intersect.bed Midbrain.macs2_peaks.narrowPeak.intersect.bed Hindbrain.macs2_peaks.narrowPeak.intersect.bed Liver.macs2_peaks.narrowPeak.intersect.bed Stomach.macs2_peaks.narrowPeak.intersect.bed \
   > CTCF.intersect.peaks.bed 
```

Then, using ``deepTools`` we extract the coverage of the peaks per sample and plot their correlation:

```
python multiBamSummary BED-file \
   --BED CTCF.intersect.peaks.bed \
   --bamfiles Forebrain_1.rmdup.wo_black.bam \
   Forebrain_2.rmdup.wo_black.bam Forebrain_ctrl.rmdup.wo_black.bam Heart_1.rmdup.wo_black.bam Heart_2.rmdup.wo_black.bam Heart_ctrl.rmdup.wo_black.bam Hindbrain_1.rmdup.wo_black.bam Hindbrain_2.rmdup.wo_black.bam Hindbrain_ctrl.rmdup.wo_black.bam Intestine_1.rmdup.wo_black.bam Intestine_2.rmdup.wo_black.bam Intestine_ctrl.rmdup.wo_black.bam Kidney_1.rmdup.wo_black.bam Kidney_2.rmdup.wo_black.bam Kidney_ctrl.rmdup.wo_black.bam Liver_1.rmdup.wo_black.bam Liver_2.rmdup.wo_black.bam Liver_ctrl.rmdup.wo_black.bam Lung_1.rmdup.wo_black.bam Lung_2.rmdup.wo_black.bam Lung_ctrl.rmdup.wo_black.bam Midbrain_1.rmdup.wo_black.bam Midbrain_2.rmdup.wo_black.bam Midbrain_ctrl.rmdup.wo_black.bam Stomach_1.rmdup.wo_black.bam 	Stomach_2.rmdup.wo_black.bam Stomach_ctrl.rmdup.wo_black.bam \
   --outFileName CTCF_intersect.npz \
   --extendReads=110 \
   --labels Forebrain_1 Forebrain_2 Forebrain_ctrl Heart_1 Heart_2 Heart_ctrl Hindbrain_1 Hindbrain_2 Hindbrain_ctrl Intestine_1 Intestine_2 Intestine_ctrl Kidney_1 Kidney_2 Kidney_ctrl Liver_1 Liver_2 Liver_ctrl Lung_1 Lung_2 Lung_ctrl Midbrain_1 Midbrain_2 Midbrain_ctrl Stomach_1 Stomach_2 Stomach_ctrl 

python plotCorrelation \
   --corData CTCF_intersect.npz \
   --plotFile CTCF_ind.correlation.pdf \
   --outFileCorMatrix CTCF_ind.correlation_matrix.txt \
   --whatToPlot heatmap \
   --corMethod spearman  \
   --plotTitle  CTCF_ind
```

Open the ``CTCF_ind.correlation.pdf`` plot.

>Q.Is the pattern of library clustering consistent with biological differences between the samples and the cell lines?


Coverage distribution over reference points (deepTools) ???
-----------------------------------------------------------

Now we can inspect the coverage distribution focusing only on the peaks, following the previous steps but now using the peak regions instead of the TSS:: 

	computeMatrix  reference-point -S Forebrain_1.rmdup.wo_black.bw -R Forebrain.macs2_peaks.narrowPeak.intersect.bed -b 2000 -a 2000 --outFileName \
	Forebrain_1.rmdup.wo_black.peak.dat --referencePoint=center --sortRegions=descend --sortUsing=mean

	python plotHeatmap --matrixFile Forebrain_1.rmdup.wo_black.peak.dat --outFileName Forebrain_1.rmdup.wo_black.peak.pdf --sortRegions descend --sortUsingmean


**Q.**
	








***
###Next: [ChIPseq VI: Motif analysis] (https://github.com/bcfgothenburg/tmp/wiki/ChIPseq-VI:-Motif-analysis)
###Previous: [ChIPseq IV: Library enrichment] (https://github.com/bcfgothenburg/tmp/wiki/ChIPseq-IV:-Library-enrichment)