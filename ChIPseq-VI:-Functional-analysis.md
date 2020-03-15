_Course: VT20 Bioinformatics in Genomics (SC00027)_
<hr>

As with any other sequencing application, whenever we end up with lists of genes, we would like to investigate 
what are their functions and/or to which pathways they belong to. 

The first thing to do is to annotate our peaks, in other words, associate our genomic regions with nearby genes. 

From the peak file, ``XXX.macs2_peaks.narrowPeak``, filter the peaks so you have the 1000 most significant protein binding regions. Select the chr,start and end columns and create a new file. 
[GREAT](http://bejerano.stanford.edu/great/public/html/index.php) assigns biological meaning to non-coding genomic regions by analyzing nearby genes annotation.

* Go to the ``GREAT`` webpage
* Select ``Mouse: NCBI build 38`` and upload the list of peaks you just filtered under ``Test regions``
* Select ``Whole genome`` as background regions
* Select ``Single nearest gene`` within ``2500`` kb
* ``Submit``

As you can see ``GREAT`` annotates the regions with GO terms, different Phenotypes, etc. To get the gene annotation for our peaks, under ``Job Description`` click on ``View all genomic region-gene associations``. Save the ``Gene -> genomics regions association table``. Inspect the table.

>Q. What are your conclusions from this analysis? 

### Well done! now you have the general workflow to identify protein binding sites!

***
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT20/wiki/Bioinformatics-in-Genomics)
### Previous: [ChIPseq V: Peak calling](https://github.com/bcfgothenburg/VT20/wiki/ChIPseq-V:-Peak-calling)
***

_Developed by Marcela Dávila and Santhilal Subash, 2017._
