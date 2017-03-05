**The purpose of these exercises is to introduce you to the processing of ChIP-seq data. 
You will assess the quality of the data using different QC methods, identify enriched binding regions *(aka peaks)* 
and perform downstream analysis such as motif discovery and pathway analysis.**


>Your task is to identify genes that may be regulated by the CTCF transcription factor (TFBSs) in different mouse tissues.

>Write a report where you shortly describe the different steps taken to identify TFBSs and their functional analysis, include any details you may consider important. Incorporate relevant graphical representations and your overall conclusions.

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report

_Due to limit in time, you won't be running some analysis, but rather interpreting th_e results. These analyses can be performed using a web server (Galaxy, for instance), where you can choose an array of tools to produce the same output files you will be provided with. Throughout the practical, we include the command lines we have used in a linux environment to generate the output files._

##The Data

CTCF is a transcription factor (TF) encoded by the `CTCF` gene. 
Among other things, CTCF is involved in the regulation of transcription, chromatin architecture and RNA splicing. 

CTCF binds to DNA where this consensus sequence is present:  CCGCGNGGNGGCAG.  

For this exercise we will use data from [ENCODE](https://www.encodeproject.org/).These are the accession numbers for the alignment files used in this practical:

| Tissue    | Sample_1    | Sample_2    | Ctrl        |
|-----------|-------------|-------------|-------------|
| Forebrain | ENCFF348JLT | ENCFF643YLR | ENCFF461UIL | 
| Heart     | ENCFF121FBT | ENCFF223FXW | ENCFF931PQC |
| Hindbrain | ENCFF682ZRK | ENCFF880IOE | ENCFF193EXM |
| Intestine | ENCFF836ILC | ENCFF679LLO | ENCFF263KEN |
| Kidney    | ENCFF146SNM | ENCFF270JZZ | ENCFF731TNW |
| Liver     | ENCFF111WBO | ENCFF470MBB | ENCFF280ERM |
| Lung      | ENCFF831GJV | ENCFF780QOO | ENCFF017GWO |
| Midbrain  | ENCFF900BCK | ENCFF820ADI | ENCFF040OST |
| Stomach   | ENCFF650CYV | ENCFF148MSI | ENCFF316NAE |


The alignments were generated following the [ENCODE processing Pipeline](https://www.encodeproject.org/pipelines/),
meaning that ``bwa`` was used as alignment tools and ``mm10`` as the mouse reference genome. 
 
[Here](https://www.encodeproject.org/data-standards/chip-seq/) you can find the ENCODE3 Standards 
 

***
###Next: [ChIPseq II: Experiment and sequencing QC] (https://github.com/bcfgothenburg/Courses/wiki/ChIPseq-II:-Experiment-and-sequencing-QC)

