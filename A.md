# SmartSeq data analysis - an introduction

The aim with this practical is to introduce you to some R packages for the analysis of single cell RNAseq data (scRNAseq). In this section we will work with Smart-Seq data derived from single cells progressing through the cell cycle without prior syncrhonization. You can find more information about this study [here](https://www.sciencedirect.com/science/article/pii/S002228361730493X).

*Please have in mind that every scRNAseq project is different and since there are no golden standards yet, most of the analyses are tailored made. This is just an introduction of some of the data characteristics, principles and analyses that are general to many single cell sequencing applications.*

## The Data

The scRNA-seq data can be found at the ArrayExpress database at EMBL-EBI under accession number [E-MTAB-6142](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-6142/).
In total, we have 96 samples (cells), these were sorted according to cell cycle phases G1, S and G2/M obtaining 32 cells for each phase.

The Smart-seq2 protocol was used to generate the libraries and they were sequenced in an Illumina NextSeq500. ERCC  spike-in controls were used.




