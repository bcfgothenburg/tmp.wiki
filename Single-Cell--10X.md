## Cloupe 

### Dataset

In this practical will will focus on the expression dataset from E18 mouse. The sample contains 9K brain cells. You can find the data on the 10X [homepage](https://support.10xgenomics.com/single-cell-gene-expression/datasets/2.1.0/neuron_9k). 

Download the cloupe file `neuron_9k_cloupe.cloupe`, the quality html file `neuron_9k_web_summary.html` and the marker gene annotation `CelltypeMarkers.csv` from the [Gu-box](https://gubox.app.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca). 

To dowload the software Cloupe click the following [link](https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest). 

## Quality Control 

The cell-ranger pipeline is a software from 10X that performes the typical preprocessing steps to get to the counts (Quality filtering, mapping and quantification). Due to lack of time we skip these steps today and start at the analyzis of the cellranger outputs. To make sure that the dataset is of good quality the cellranger outputs a html file that summarizes the statistics. Have a look at `neuron_9k_web_summary.html` to display the overall sample quality. 

>Q. How many reads mapped in intronic regions?  

>Q. For this sample if you have 20K reads in a cell. How many genes to you expect to detect? 

>Q. How many barcodes has an total amount of UMIs of 2222? 

### Loupe cell browser

Loupe cell browser is a software that can perform differential expression analyses on precomputed clusters. The cellranger pipeline produces a .cloupe file that you can load into the software. Load the 9K .cloupe file into Loupe cell browser. 

There are two different clustering algorithms from cellranger. The graphbased and the K-means. 
* The `graph-based` clustering builds a sparse nearest-neighbor graph. The amount of K (neighbours) are scaled by the total amount of cells. 
* The `K-mean` clustering is instead a clustering method where the user defines the amount of K (clusters). 

>Q. Give an example of a case were you would want to use K-mean clustering over the graph-based. 

>Q. Which gene is the most significant gene for cluster 1, globally when using the graph-Based clustering? How many siginificant genes are there in this analysis when using a treshold of 0.05? Hint: You can export the all genes as a csv file. 

Maybe you know that two clusters contains two different celltypes. In that case a good idea would be to do a local comparison between these two clusters. Do a local comparison based on the graph-based clustering for cluster 1 and cluster 2. 

>Q. Which gene is the most significant gene in this comparison? 

By using the lasso tool you can define your own clusters of interest. This might be handy when you know that you have a certain cell type in a not very well defined cluster. Use this tool to create your own cluster of cells, any one that you find interesting and run an global analysis of your cluster. 

>Q. Which are your top 3 most significant genes you detected? Google them to see if they can be used as a marker. 

Finally import the file `CelltypeMarkers.csv` which contains a subset of marker genes for mouse brain cells. Click your way to the gene expression and colour the expression by Cajal-Retzius cell type (Based on the marker gene reln). Use the lasso tool to caputure the cluster. Run a global expression analysis where your Cajal-Retzius cluster is compared to all the other cells. 
 
>Q. Which is your highest expressed gene among your significant genes in your analysis? 





