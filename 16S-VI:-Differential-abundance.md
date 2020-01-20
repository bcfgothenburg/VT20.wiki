_Course: VT20 Bioinformatics in Genomics (SC00027)_
<hr>

## Differential abundance testing with ANCOM

Differential abundance testing in microbiome analysis is an active area of research. ANCOM can be applied to identify features that are differentially abundant (i.e. present in different abundances) across sample groups. It assumes that few (less than about 25%) of the features are changing between groups. 

Here we are focusing on testing differential abundance at a specific taxonomic level (L6) between the obese groups. Therefore we use a modified metadata file, that includes only the obese groups.

```
qiime feature-table filter-samples \
  --i-table table.qza \
  --m-metadata-file sample_data_OB.txt \
  --o-filtered-table table_OB.qza

qiime feature-table summarize \
  --i-table table_OB.qza \
  --o-visualization OB_table.qzv \
  --m-sample-metadata-file sample_data_OB.txt

qiime taxa collapse \
  --i-table table_OB.qza \
  --i-taxonomy taxonomy.qza \
  --p-level 6 \
  --o-collapsed-table OB-gut-table-l6.qza

qiime composition add-pseudocount \
  --i-table OB-gut-table-l6.qza \
  --o-composition-table OB-comp-gut-table-l6.qza

qiime composition ancom \
  --i-table OB-comp-gut-table-l6.qza \
  --m-metadata-file sample_data_OB.txt \
  --m-metadata-column Group \
  --o-visualization OB_l6-ancom-Group.qzv

```
Have a look at ``OB_l6-ancom-Group.qzv``

>Q. Are there any taxonomies that differ in abundance across groups?

### Great! now you have a basic workflow to analyze 16S metagenomic data!


***
### Previous: [16S VI: Taxonomical classification](https://github.com/bcfgothenburg/VT20/wiki/16S-V:-Taxonomic-classification)
### Home: [Bioinformatics in Genomics](https://github.com/bcfgothenburg/VT20/wiki/Bioinformatics-in-Genomics)

***

_Developed by Marcela Dávila, 2018._




