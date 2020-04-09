## Barplots 

A barplot is a staples diagram that shows the number of elements in different groups. We will create a barplot that shows how many individuals that have a blood pressure larger than 90, and how many are below.

1. Use the package `tidyverse` and the function `mutate()` to calculate which
    of the subjects have high vs low blood pressure as mentioned above,
    create a new variable named `HighBP`. Then create a barplot of this
    variable with ggplot.

## Boxplot 

2. Make a boxplot of glucose, grouped by diabetes status, color the boxes by diabetes status.

3. Install and load the R package `ggsignif`. Next add the geom
    `geom_signif()` to add a p-value for comparing the glucose level of
    the diabetics to the glucose level of the non-diabetics, by using a
    Mann-Whitney or Wilcoxon test. Check the help of `geom_signif()` for
    details. Is there a significant difference between the groups?

***
### Next: [Heat Maps](https://github.com/bcfgothenburg/VT20/wiki/Visualization-IV:-Heat-Maps) 
### Prev: [Histograms & Scatterplots](https://github.com/bcfgothenburg/VT20/wiki/Visualization-II:-hist-scatter) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 
