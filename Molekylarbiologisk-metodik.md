_BMA043 Molekylärbiologisk metodik_

***
[Lecture](https://github.com/bcfgothenburg/VT20/blob/master/BMA_2020.pdf)
***

## Laboration Bioinformatik 

### NCBI - blast

Följande "read" kommer från en hund som sekvenserats och ser ut så här i FASTQ filen:

```
@HWI-D00457:92:C625RANXX:4:1305:7506:65895 2:N:0:TCCGGAGAGGCTCTGA
TCATAGGTCATCCACAAGTGATGTTTATGGAACCACATCGCATTGTACAGCCACTCTCGGAAGTAGGACTTGCTCCAGCGGGTCTGCTGGTTTAACCATCTGAGATACTCTATAGGCGTCTCCG
+
?ABBBGGGGGCFFGGEGEGGDF;=@GDGGGGGDGGGGGEGG<FBGFGGB@CBFGEGGEGGGG@CC1BGGGGGG@GGGGGGGGBAGEGGGGCFGGGGCCGEGGGGFGCDFFGEGG0CD.>>C@DG
```
Du ska nu använda BLAST och se om det går att hitta denna eller en liknande sekvens i en databas.  Kopiera den del som utgör sekvens och klistra in i [BLASTN](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome). Använd default settings. Klicka på BLAST.

> Q1. Vilken gen hamnar högst upp listan? 

> Q2. Vilken organism har högst score och bäst e-value?

> Q3. Nämn några fler organismer i toppen av listan.

### UCSC - blat

Gå nu till [UCSC](https://genome.ucsc.edu/). Använd ``“Tools Blat”`` i menyn och välj människa. Klistra in din sekvens och klicka på submit. Om sekvensen mappar till flera ställen välj den som har högst score. 

> Q4. Hur lik är denna sekvens från hund vid jämförelse som här med människa i %? 

Klicka på länken browser.

> Q5. Hittar du samma gen som när du använde BLASTN?

> Q6. Ligger denna sekvens i en intron eller exon? 

Zooma ut så mycket så att du ser hela genen.

> Q7. Hur många exoner har den här genen?

Leta i vänster kanten efter ``“Cons 100 Verts”``. 

> Q8. Kan du säga vilken del av genen som är mest lik, d.v.s. konserverad mellan arter?

### NGS - mutation identification

Blood from an individual with Alpers syndrome (a progressive neurodegenerative disorder) was sequenced to identify the mutation(s) repsonsible(s) for the disease. After analyzing the data, researchers ended up with a list of mutations in VCF format. Download the file: [Alpers.zip](https://github.com/bcfgothenburg/VT20/blob/master/Alpers.zip), unzip it and open it in Excel.

Lines starting with ``##`` are the HEADER. 

Some statistics are displayed for each predicted variant, their explanation can be found at the ``##FORMAT`` or ``##INFO`` lines.

>Q9. What does ``DP`` stand for and what does it mean?

When the variants were predicted, as a quality step they are flagged according to different parameters. These filters can be found in the ``##FILTER`` lines.

>Q10. If a mutation has been labeled as ``LowDP``, how many "reads" do you expect that mutation to have?

Now let's reformat the file so we can identify the disease causing mutation(s).

1) In ``Column J`` we have information about the Genotype (GT), Allele Depth (AD), Depth (DP), Genotype quality (GQ) and a quality score (PL). As you can see, these are separated by ``:``. 

   * Select the data of ``Column J``
   * Go to ``Data -> Text to Columns``
   * Select ``Delimited``
   * Tick ``Other`` and type `:`, click ``Next``
   * Make sure the first column is selected (you can see it in black), and select ``Text``
   * Click ``Finish``

   Now that the data has been separated, modify/add titles so it looks like this:

      <img src="https://github.com/bcfgothenburg/VT20/blob/master/titles.png"  height="50%" width="50%"><br>

2) In ``Column H`` we have annotation information about the variants, such as: Gene, aminoacid change and impact, etc. These are separated by ``|``.

   * Copy ``Column H`` to ``Column O``
   * Select the data of ``Column O``
   * Go to ``Data -> Text to Columns``
   * Select ``Delimited``
   * Tick ``Other`` and type `|`, click ``Next``
   * Change the columns ``SYMBOL``, ``EXON`` and ``INTRON`` to ``Text``. 
   * Click ``Finish``

3) Select the entire row that starts with ``#CHROM`` and click on the "funnel" icon in the Toolbar: <img src="https://github.com/bcfgothenburg/VT20/blob/master/funnel.png" height="3%" width="3%">

Filter your variants to identify disease causing candidates. Remember that we are looking for mutations that:

* are statistically significant (QUAL column)
* are highly covered (depth column)
* are within a protein coding gene (BIOTYPE column)
* cause a change in the protein sequence (CONSEQUENCE or AMINO_ACIDS columns), and
* which aminoacid change is damaging to the protein (SIFT and PPOLYPHEN columns)

You also need to know that this is a recessive disease (genotype column)

>Q11. Which are your candidate genes?

>Q12. How would you narrow down your list even further?


<!--

Följande är hämtat från en vcf -fil där vi har ser genotypen för 9 individer (människa) på en position. När vi mappade alla ”reads” så användes referensen hg19:

```
14	23876365	.	C	T	273.91	.	AC=1;AF=0.056;AN=18;BaseQRankSum=1.97;ClippingRankSum=-2.300e-02;DP=259;ExcessHet=3.0103;FS=9.037;MLEAC=1;MLEAF=0.056;MQ=60.00;MQ0=0;MQRankSum=-9.050e-01;QD=9.78;ReadPosRankSum=-3.950e-01;SOR=1.250	GT:AD:DP:GQ:PL	0/0:30,0:30:87:0,87,1305	0/0:23,0:23:57:0,57,855	0/0:28,0:28:84:0,84,842	0/0:40,0:40:99:0,104,1283	0/0:27,0:27:81:0,81,834	0/0:26,0:26:72:0,72,805	0/1:16,12:28:99:308,0,372	0/0:32,0:32:90:0,90,1039	0/0:25,0:25:72:0,72,859
```

Det vi ser här är en variant där referensen har ``C`` men 1 patient vi har sekvenserat har ett ``T`` på denna position. 

> Q9. På vilken kromosom och på vilken position ligger varianten? 

> Q10. Är patienten heterozygot eller homozygot för denna variant? (Tips se föreläsning)

> Q11. Hur många reads täcker denna position hos denna patient?

Använd UCSC igen. Välj ``människa assembly hg19``.  Klicka på ``default tracks``. Skriv in kromosom och position med samma format som rutan till vänster.  Klicka på go.

Zooma ut gånger 10.

> Q12. Vilken gen ligger denna variant i? 

> Q13. Vilken aminosyra har referensen på denna position? 

> Q14. Ligger genen på ``+`` eller ``-`` strand? 

> Q15. Kommer aminosyran att ändras hos patienten? Till vilken aminosyra?
Tips: tänk på vilket ”håll genen går” när du läser sekvensen. Zooma ut så mycket så du ser introneerna.

Klicka på gennamnet ute i vänsterkanten.  

> Q16. Finns några kända sjukdomar kopplade till denna gen?

Zooma in hela vägen till din postion igen. Scrolla ner och välj under rubriken Variation ``All SNPs(150) dense``. Klicka refresh.

> Q17. Finns det någon känd SNP på denna position?

Klicka på SNPen. Du får först ett rs-nummer ute i vänsterkant. Klicka på detta.

> Q18. Vilken allele frekvens har i så fall varianten i den testade befolkningen?

Zooma nu ut så du har 600 baser i fönstret.  I menyn välj ``view – DNA`` och klicka på ``get DNA``.
Vi vill veta om fler patienter har denna variant. Därför ska du nu designa primers så att vi kan amplifiera den här sekvensen.

Klistra in sekvensen i detta program: [Primer3](http://bioinfo.ut.ee/primer3-0.4.0/). Klicka ``Pick Primers``.
Välj några av de föreslagna primers. 

> Q19. Kolla först varje primer för sig med BLAT så att de är unika, d.v.s bara binder på ett ställe i genomet.

Använd sedan ``Tools – In Silico PCR`` och klistra in både forward (left) och reverse (right) primer. Tänk på att kontrollera att din SNP kommer att amplifieras. 

> Q20. Visa resultat för läraren när du är nöjd
-->

***
### [Home](https://github.com/bcfgothenburg/VT20/wiki)
***

_Modified by Marcela Dávila, 2020._ 
_Modified by Katarina Truvé, 2019._ 
_Developed by Tore Samuelsson_



