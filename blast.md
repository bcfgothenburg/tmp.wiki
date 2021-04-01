### Course: VT21 Unix applied to genomic data (SC00036)
<hr>


**Here we will extract homologous sequences to the spike protein of the coronavirus and identify possible sequence motifs.**

SARS-CoV carries the _S_ gene which encodes for the spike glycoprotein responsible for the fusion of the virus membrane with the host membrane. Download the protein from the Uniprot database, using this link: https://www.uniprot.org/uniprot/P59594.fasta. _Note:_ You can use ``wget``

>**Q1. How long is the sequence?**

<!--more P59594.fasta  | grep -v ">" | fold -1  |cat -n | tail-->


To investigate if we can find homologous sequences in other organisms, we will be using [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi), a tool that finds regions of similarity between biological sequences. 

The first step is to set up the database where we will be searching for our protein:
* Create a ``db`` directory
* Run the following code to download the nucleotide virus database from the NCBI
```
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/Viruses/all.fna.tar.gz; tar -zxf all.fna.tar.gz -C db; find . -name '*.fna' -exec cat {} \; > ncbi_genome_viruses.fasta
```

When you download the virus database, each organism is downloaded separately (one directory per organism), thus we need to extract them and concatenate the sequences in one single file.
 
* Extract the tarball
* 








* PART I: sequence analysis 
* PART II: motif analysis 

## Part I: BLAST

There are three options for commandline blast: blastn, blastx, blastp. For these exercises we will be using nucelotide blast, ``blastn``. 
BLAST is already installed, however, we will need to download some reference sequences for comparison. 

First create a directory to place the files you will download.


In previous exercises, you have learned about ``wget`` . Try to understand the rest of the command. What do the different options do (tex. ``-zxf``, ``-exec``,``-C``) ?

This fasta file you have created will serve as the database for which we will search our query ``rt.fa``


>**Q1. How many of the virsus that you downloaded from ncbi come from the coronavirus? How many come from a humans (H.sapiens)? How many are human coronavirus? Show the commands used to used to answer these questions.**

There are a number flags you can use for both blast and ``makeblsatdb``. Use the command ``blastn -h`` or ```makeblastdb -help ``` to see the options. 

The first step is to build a blast database for each sequence in the reference we want to search. 

```
makeblastdb -in ncbi_genome_viruses.fasta -input_type fasta -dbtype nucl -out nucl_virus_db
```

Now we can run the actual blast command:

```
blastn -db nucl_virus_db -query /home/marcela/unix/files/rt.fa -evalue 1e-3 > blastout.default
```

>**Q2. Look at the top hit of the output file. What was the percent identity? How many unique sequence matches did you get overall? **

A number of parameters control the speed of a BLAST search and the most important of these is the seeding parameter, or word size. The 'word size' is important for string searching overall but, blast demonstrates a biological application of a search algorith.
  
blastp uses both word size and a score threshold to determine seeds while blastn uses only word size and requires  a perfect match between the query and the subject to seed a search. 
blastn is optimized to find very similar sequences using an algorithm called megablast that has a default word size of 28; more traditional blastn searches use a word_size of 11. 

We can  experiment with word sizes by checking a range from 9 to 19, using odd values only.

How do you think changing the word size will affect search sensitivity and speed? 

First figure out how to change the word-size by getting help on blastn:

```
blastn -help | more
```

Instead of typing the same command multiple times, try to use a for loop.
The start of the code required for the for loop is writen below but, you will need to complete it to get this to run. Make sure the results are saved to separate files that includes the word size in the file name. 
Keep the evalue cutoff of 1e-3 but set the max_target_seqs filter to 10000 so we can see how many hits we are getting.

```
for ((ws=9; ws < 20; ws=ws+2)) 
  do  
    echo "starting word size $ws"; 
    #blastn [your code]
done
```

>**Q3. Look at the sequences that produce hits from your first blast command and from the first file generated in this for loop, are they the same? What are the species of the top 5 matches you find with word size 9 and 13 compared to your first blast search? **

>**Q4. How did word size affect sensitivity? How many hits did you get for each file, respectively? Include the code you used to find your answer.**

## Part II: MEME

First we need to install [MEME](https://meme-suite.org/meme/doc/install.html?man_type=web), a software tool for finding patterns in sequences.

Download and unzip the software:
```
wget https://meme-suite.org/meme/meme-software/5.3.3/meme-5.3.3.tar.gz
tar zxf meme-5.3.3.tar.gz
```

Then follow the installation steps given from the website (make sure to replace the installation path with wherever you downloaded the software):

```
cd meme-5.3.3/
./configure --prefix=/home/path_to_my/meme_download --enable-build-libxml2 --enable-build-libxslt
make
make test
make install
```

Next we need to modify our ~/.profile to run meme via commandline:

```
nano ~/.bash_profile
export PATH=/home/path_to/meme_installation/bin:/home/path_to/meme_installation/libexec/meme-5.3.3:$PATH
source ~/.bash_profile
```

Now we can run meme with default parameters:

```
meme /home/marcela/unix/files/rt.fa -dna -mod oops -pal -o my_output_name
```

>**Q5. What distribution model are you using in the default command? What other distribution models can we use? **

Lets try searching for motifs using different parameters. Check the [website](https://meme-suite.org/meme/doc/meme.html) for different parameters you can use to identify motifs. 

Search for morifs with

1. on both DNA strands
2. A different model than 'oops'

Make sure to change the output name from above so that you do not overwrite your output files.

>**Q6. What are some of the differences you can see between your default search and 1? What about your default search and 2? Which search seemed to return the best results and why?**





***
### Next: [Unix VII: Disease causing mutations](https://github.com/bcfgothenburg/VT21/wiki/Unix-VII:-Disease-causing-mutations) 
### Previous: [Unix V: NGS data quality](https://github.com/bcfgothenburg/VT21/wiki/Unix-V:-NGS-data-quality) 




***

_Developed by Alina Orozco and Marcela Dávila, 2021._