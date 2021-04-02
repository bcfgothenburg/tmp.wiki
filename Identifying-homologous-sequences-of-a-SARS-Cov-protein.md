### Course: VT21 Unix applied to genomic data (SC00036)
<hr>


**Here we will extract homologous sequences of the coronavirus spike protein and identify possible sequence motifs.**


***
![Motif](https://github.com/bcfgothenburg/VT21/blob/main/motif.png)
***

SARS-CoV carries the _S_ gene which encodes for the spike glycoprotein responsible for the fusion of the virus membrane with the host membrane. Download the protein from the Uniprot database, using this link: https://www.uniprot.org/uniprot/P59594.fasta. _Note:_ You can use ``wget``

>**Q1. How long is the sequence?**

<!--more P59594.fasta  | grep -v ">" | fold -1  |cat -n | tail-->


To investigate if we can find homologous sequences in other organisms, we will be using [BLAST+ executables](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download), a suite of command-line tools to run BLAST in the command line. This allows users to perform BLAST searches on their own server without size, volume and database restrictions. And it can be integrated directly into workflows.



The first step is to set up the database where we will be searching for our protein:
* Create a ``db`` directory
* Go into the directory
* Download the nucleotide virus database from the NCBI, use ``ftp://ftp.ncbi.nlm.nih.gov/genomes/Viruses/all.fna.tar.gz`` and ``wget``
* Extract the data 

Have a look at the data. As you see, each organism is downloaded separately (one directory per organism) 

* Concatenate all the ``*fna`` files into a file named ``ncbi_genome_viruses.fasta``
<!--
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/Viruses/all.fna.tar.gz; tar -zxf all.fna.tar.gz -C db; find . -name '*.fna' -exec cat {} \; > ncbi_genome_viruses.fasta
-->

>**Q2. How many coronavirus genomes are in the database? How many come from Human?**
<!--
grep ">" ncbi_genome_viruses.fasta  | grep corona -i | grep genome -c
41
grep ">" ncbi_genome_viruses.fasta  | grep corona -i | grep human -i | grep genome -c
3
-->

* Build the database using ``makeblastdb``, one of the tools from BLAST+ that produces BLAST databases from FASTA files. If you type ``makeblastdb -h`` you will get information on all the flags you can use. For this exercise, use the following flags with the correct parameters:

```
  -in            input_file                         
  -input_type    type
  -dbtype        molecule_type
  -parse_seqids
  -out           ncbi_genome_viruses_db
```

<!--
makeblastdb -in ncbi_genome_viruses.fasta -input_type fasta -dbtype nucl -out ncbi_genome_viruses_db -parse_seqids
-->



Now, let's check if there are homologous sequences of the ``human spike protein`` in our virus database. ``blast`` is a tool that finds regions of similarity between biological sequences and there are different flavors: blastn, blastx, blastp and tblastn (check the [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) webpage to read about the programs). We will be using ``tblastn``, run it using: 

```
   -db       database_name
   -query    input_file
   -out      P59594.blastout
```

Remember that you can type ``tblastn -h`` to check the different flags and you can add other thresholds if you want.

<!--
tblastn -db ncbi_genome_viruses_db -query P59594.fasta -out P59594.blastout
-->

Inspect ``P59594.blastout``. You will see it is the same report format if you would use the web application. 

>**Q3. From which organisms are the best hits? Are the sequences with high E-values coronaviruses?**

This is a difficult format if you would like to automate a process. Rerun your command adding ``-outfmt 6`` and save the output as ``P59594.tab.blastout``. The column names are: 

```
   1  qaccver   means Query accesion.version
   2  saccver   means Subject accession.version
   3  pident    means Percentage of identical matches
   4  length    means Alignment length
   5  mismatch  means Number of mismatches
   6  gapopen   means Number of gap openings
   7  qstart    means Start of alignment in query
   8  qend      means End of alignment in query
   9  sstart    means Start of alignment in subject
   10 send      means End of alignment in subject
   11 evalue    means Expect value
   12 bitscore  means Bit score
```

Usually hits with E-values less than 0.001 show good degree of similarity while hits with greater E-values show a distant phylogenetic relationship.

>**Q4. How many sequences have E-value equal or greater than 0.001?. Comparing the length of our protein (see Q1) to the alignment length of the hits we found, what is the range (in percentage) of the hits with E-value less than 0.001?**
<!--
 more P59594.tab.blastout | awk '$11<=0.001{print $0}' | wc -l
57
more P59594.tab.blastout    | awk '$11>0.001 {print 100*$4/1255,$0}'| cut -f1| sort -n
4.54183 to 8.5259 
-->

Let´s extract the sequences. As an example, take the first identifier of your blast table and run ``blastdbcmd``, a tool to extract sequences from a BLAST database. Use:

```
  -db       dbname
  -dbtype   molecule_type
  -entry    sequence_identifier
  -range    numbers
```
 
<!--
blastdbcmd -db ncbi_genome_viruses_db -dbtype nucl -entry NC_007803.1 -range 21492-25256
-->

Now, automate the process to extract all the sequences of your results and save them in a file named ``P59594_hits.fasta``. Remember to check ``blastdbcmd -help`` for more options.

<!--
more P59594.tab.blastout   | awk '{print "blastdbcmd -db ncbi_genome_viruses_db -dbtype nucl -entry " $2" -range "$9"-"$10" >> P59594_hits.fasta"}'

more P59594.tab.blastout    | awk '{print $2,$9"-"$10}'  > hits.range
 blastdbcmd -db ncbi_genome_viruses_db -dbtype nucl -entry_batch hits.range -out P59594_hits.fasta
-->


Now, let´s find some motifs. First we need to install [MEME](https://meme-suite.org/meme/index.html), a software tool for finding patterns in sequences.

* Download and untar the software from ``https://meme-suite.org/meme/meme-software/5.3.3/meme-5.3.3.tar.gz``
<!--
wget https://meme-suite.org/meme/meme-software/5.3.3/meme-5.3.3.tar.gz
tar zxf meme-5.3.3.tar.gz
-->
* Following the installation steps given at the [website](https://meme-suite.org/meme/doc/install.html?man_type=web), go into the newly created ``meme`` directory
* Run the following command to configure the file to do the installation, make sure to replace the installation path with wherever you downloaded the software: 
```
./configure --prefix=/home/path_to_my/meme_download --enable-build-libxml2 --enable-build-libxslt
```

* Run the actual installation process:
```
make
make test
make install
```
Have a look under the ``bin`` directoy, you should see ``meme`` as an executable program along with other programs.

* To run ``meme`` via the command line without having to type the absolute path, open your ``~/.bash_profile`` with a text editor and add the following line (don´t forget to add the correct path):

```
export PATH=/home/path_to/meme_installation/bin:/home/path_to/meme_installation/libexec/meme-5.3.3:$PATH
```
* Save the document and close it
* Run this command to excute the ``export`` command you just added:
```
source ~/.bash_profile
```

Now you can run ``meme`` with default parameters to identify possible motifs in ``P59594_hits.fasta``.

<!--
meme P59594_hits.fasta 
-->

Have a look at the ``html`` report. Remember you can use ``firefox`` to open it.

>**Q5. Was the motif found in all the samples? Where in the sequences was the motif found? How can you detect more motifs?**






***
### Next: [Unix VII: Disease causing mutations](https://github.com/bcfgothenburg/VT21/wiki/Unix-VII:-Disease-causing-mutations) 
### Previous: [Unix V: NGS data quality](https://github.com/bcfgothenburg/VT21/wiki/Unix-V:-NGS-data-quality) 




***

_Developed by Alina Orozco and Marcela Dávila, 2021._