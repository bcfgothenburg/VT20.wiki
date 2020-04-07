## Multiple testing

Here we will use a gene expression data from the leukemia ALL/AML study
of Golub et al. (1999). Load the leukemia dataset:

``` r
require(multtest)
data(golub)
```

1.  Check which objects are loaded with this dataset.

2.  Take a look at the data with the different functions you have
    learned through last week of the course. Hint: try to figure out how
    many samples and proteins this dataset contains, how would you
    describe the distribution of the protein expression values?

3.  Make a boxplot showing one box for each of the variables in `golub`.

4.  Treated and controls are defined with the vector `golum.cl`. Use
    this to perform a wilcoxon/Mann-Whitney test comparing the gene
    expression of the two groups for each gene. Below is code for how to
    do this using the apply
    function.

``` r
res<- apply(golub, 1, function(x) c(wilcox.test(x~golub.cl)$p.value))
```

5.  How many proteins have a p-value below 0.05?

**Use the R function `p.adjust` to adjust the p-values for multiple
testing.**

6.  Try out a few of the different adjustment methods, at least fdr and
    bonferroni. Compare the results.

***
### Prev: [Exploratory analysis](https://github.com/bcfgothenburg/VT20/wiki/ExpDesign-II:-Exploratory-Analysis)
### Next: [Power and Sample Size](https://github.com/bcfgothenburg/VT20/wiki/ExpDesign-IV:-Power-Sample-Size) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming)  