## Cloupe 

### Downloads

In this practical will will focus on the expression dataset from E18 mouse. The sample contains 9K brain-cells. You can find the data [here](https://support.10xgenomics.com/single-cell-gene-expression/datasets/2.1.0/neuron_9k). 

Download the cloupe file (neuron_9k_cloupe.cloupe) and the quality html file (neuron_9k_web_summary.html) from [here](https://gubox.app.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca). 

If you have not installed the Loupe cell browser already you can find it [here](https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest)

## Quality Control 

Have a look at the summary report to display the sample quality. 

>Q. How many reads mapped in intronic regions?  

>Q. For this sample if you have 20K reads in a cell. How many genes to you expect to detect? 

>Q. How many barcodes has an total amount of UMIs of 2222? 

### Loupe cell browser

Load the 9K cloupe file into Loupe cell browser and answer the following following questions. 

>Q. What is the difference between graph based and kmer clustering? When would you prefer one over the other? 

>Q. Which gene is the most significant gene for cluster 1, globally when using kmer clustering? How many siginificant genes are there in this analysis when using a treshold of 0.05? 

>Q. Which gene is the most significant gene when comparing cluster 1 and cluster 2 locally? 

Use the lasso tool to create your own cluster of cells, any one that you find interesting and run an global analysis of your cluster. 

>Q. Read about your top 3 highest significant genes. Did you detect any cell markers? 

Finally import the list that defines marker genes. Do a global expression analysis for the celltype *** 
>Q. Which is your highest expressed gene among your significant genes in your analysis? 

## Cell Ranger R-kit 




