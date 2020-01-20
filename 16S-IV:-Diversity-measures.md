_Course: VT20 Bioinformatics in Genomics (SC00027)_
<hr>

Diversity measurements help you describe ecological properties in your community. You can find more information [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4517945/).

``QIIME`` calculates the following diversity metrics as default:

* Alpha diversity
  * Shannon’s diversity index (a quantitative measure of community richness)
  * Observed OTUs (a qualitative measure of community richness)
  * Faith’s Phylogenetic Diversity (a qualitiative measure of community richness that incorporates phylogenetic relationships between the features)
  * Evenness (or Pielou’s Evenness; a measure of community evenness)
   
* Beta diversity
  * Jaccard distance (a qualitative measure of community dissimilarity)
  * Bray-Curtis distance (a quantitative measure of community dissimilarity)
  * unweighted UniFrac distance (a qualitative measure of community dissimilarity that incorporates phylogenetic relationships between the features)
  * weighted UniFrac distance (a quantitative measure of community dissimilarity that incorporates phylogenetic relationships between the features)

## Alpha diversity

This measurement is often estimated as the number of species in a community (species richness).

```
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 29000 \
  --m-metadata-file sample-metadata.tsv \
  --output-dir core-metrics-results

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/faith_pd_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/faith-pd-group-significance.qzv

qiime diversity alpha-group-significance \
  --i-alpha-diversity core-metrics-results/evenness_vector.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization core-metrics-results/evenness-group-significance.qzv

qiime diversity alpha-rarefaction \
  --i-table table.qza \
  --i-phylogeny rooted-tree.qza \
  --p-max-depth 29000 \
  --m-metadata-file sample_data.tsv \
  --o-visualization alpha-rarefaction.qzv
```
There are a lot of visualizations, so let's focus on the ``unweighted_unifrac_emperor.qzv`` file. Select different colors/shapes to visualize the ``Gender`` and ``Group``. Use the tabs on the upper right corner.

>Q. Do you see any obvious clustering?

Now have a look at ``faith-pd-group-significance.qzv``. Remember that this metric will give us information about the richness of the community.

>Q. Is there any statistical difference in terms of the microbial community richness if you compare the ``Gender``? What about if you look at the ``Group`` comparison?

Open ``evenness-group-significance.qzv``. 
 
>Q. Are there any statistical differences in the microbial community evenness when you look at the ``Group``? What does this mean?

Have a look at the ``alpha-rarefaction.qzv`` file. Select the ``observed_otus`` Metric.

The ``top plot`` is an alpha rarefaction plot, and is primarily used to determine if the richness of the samples has been fully observed or sequenced. If the lines in the plot appear to “level out” (i.e., approach a slope of zero) at some sampling depth along the x-axis, that suggests that collecting additional sequences beyond that sampling depth would not be likely to result in the observation of additional features. If the lines in a plot don’t level out, this may be because the richness of the samples hasn’t been fully observed yet (because too few sequences were collected), or it could be an indicator that a lot of sequencing error remains in the data (which is being mistaken for novel diversity).

>Q. How many OTUs we would've identified at a sequence depth of 6K?

>Q. Do you think we would've gain something (identified more OTUs) by reaching a sequencing depth of 50M? 


The ``bottom plot`` illustrates the number of samples that remained in each group when we set up a sampling depth of 29000 (see code above). This threshold is often the median value of the ``Sequence count`` from the ``table.qzv``.

>Q. If we follow this recommendation, which value should be use as sampling depth? 

## Beta diversity

This measures the diversity among communities.

```
qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Group \
  --p-pairwise \
  --o-visualization core-metrics-results/unweighted-unifrac-group-significance.qzv 

qiime diversity beta-group-significance \
  --i-distance-matrix core-metrics-results/unweighted_unifrac_distance_matrix.qza \
  --m-metadata-file sample-metadata.tsv \
  --m-metadata-column Gender \
  --p-pairwise \
  --o-visualization core-metrics-results/unweighted-unifrac-gender-significance.qzv 
```

Inspect the ``unweighted-unifrac-group-significance.qzv`` and ``unweighted-unifrac-gender-significance.qzv`` files.

>Q. Are the associations between ``Gender`` and differences in microbial composition statistically significant? How about ``Group``? 


***
### Next: [16S V: Taxonomic classification](https://github.com/bcfgothenburg/VT20/wiki/16S-V:-Taxonomic-classification)
### Previous: [16S III: Clustering](https://github.com/bcfgothenburg/VT20/wiki/16S-III:-Clustering)
***

_Developed by Marcela Dávila, 2018._

