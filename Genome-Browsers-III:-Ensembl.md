_Course: VT20 Bioinformatics in Genomics (SC00027)_
<hr>

**The purpose of these exercises is to introduce you to Ensembl, and their retrieval engine BioMart**

>Provide answers to questions that are marked with 'Q'.
   
## The Browser

Go to the [Ensembl](http://www.ensembl.org/index.html) genome browser and chose the human assembly ``GRCh37/hg19``.

For comparison we will look at the same gene as we have done previously F9 (``ENSG00000101981``)

Answer the following questions:

>Q1. How many transcripts were found for this gene?

>Q2. One of the transcripts is not protein coding. How many exons were found for this transcript?

>Q3. What is the length in bps of the protein coding transcripts?

Click on the link for the transcript ID in question.

>Q4. What is the location? (chromosome? bps? and strand?)

>Q5. How many residues do the translated proteins have?

Click at the ``Gene`` tab.

>Q6. How many orthologues does this gene have in Ensembl?  Was it the same in NCBI?

Ensembl has some nice features to highlight functional elements in the nucleotide or amino- acid sequence. 

Click on the ``Gene`` tab at the top of the page then on ``Sequence`` to the left and scroll down.

>Q7. What is the nucleotide sequence for exon no 2 (copy, paste)?

Now choose the transcript ``F9-001``, click on it and then ``Exons`` to the left. Scroll down and check how the sequence has now been annotated for instance known variants. 

>Q8. How many known stopgain variants can you find in exon 2?

Then click on ``Protein`` to the left. Scroll down.

>Q9. Can you locate the same amino acid sequence as we previously identified in UCSC for the smallest exon? (copy, paste)

## BioMart

Now let's do some data mining. We will identify what genes are found in the sheep, ``Ovis aries``, 
that are orthologues to human coding genes related to coagulation.

Go to [BioMart](http://www.ensembl.org/biomart/martview/5ac9b47cf3ebe667be370e92839a6277)

First, let's identify the human coding genes that are related to coagulation. Select the following:

 * Database : Ensembl Genes 99
 * Dataset : Human genes (GRCh38.p13)
 
On your left click on ``Filters``. Select only protein coding genes: ``Gene -> Gene type -> protein_coding``. **Find the text by scrolling through the window**. 
And then under ``Gene Ontology`` select ``GO Term Name`` and type ``coagulation``, this will restrict
our genes to those that are somehow involved in the coagulation process.

Then we need to select what information we would like to display. On the left menu click on ``Attributes``, then select 
``Features -> External -> GO -> Go Term Definition``.

Click on ``Count``  at the top of the page.

>Q10. How many coding genes are involved in coagulation?

By clicking on the results you will see the list of genes, and we can corroborate that they are involved in coagulation
by reading the GO term definition.

Now, let's extract the sheep ortologues of these genes. Click on ``Filters -> MULTI SPECIES COMPARISONS -> Homologue filters -> Orthologous Sheep Genes``. **Find the text by scrolling through the window**. Then click ``Attributes -> Homologues -> ORTHOLOGUES [P-T]`` and select ``Sheep gene name, Sheep chromosome/scaffold name, Sheep chromosome/scaffold start (bp), Sheep chromosome/scaffold end (bp)`` and ``Sheep orthology confidence [0 low, 1 high]``. Count and Get the results.

>Q11. How many genes did you find that were orthologues?

***
### Previous: [Genome Browsers II: UCSC](https://github.com/bcfgothenburg/VT20/wiki/Genome-Browsers-II:-UCSC)

### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT20/wiki/Bioinformatics-in-Genomics)
***
_Developed by Katarina Truvé, 2017_