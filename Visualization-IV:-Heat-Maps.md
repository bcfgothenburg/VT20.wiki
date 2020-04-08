## Heatmaps and PCA plots

### Heatmaps

12. In this exercise we will use another dataset. The code below will
    create a folder called `data`, and download the dataset to that
    folder.

``` r
dir.create("data")
 
download.file(url = "https://tinyurl.com/mine-data-csv", 
              destfile = "data/mine-data.csv")
```

13. read the data into R using a suitable function. Check the properties
    of the datasets using e.g. `str()`.

14. Next, we will use the function `pivot_longer()`, included in the
    `tidyr` package (and hence also the `tidyverse` package), to change
    the format of the dataset from a wide to a long format. Instead of
    one column for each bacteria, we want one column with bacteria name
    and one column with the values of each measurement.

15. Now we will make a heatmap using `ggplot`. For this we use the geom
    `geom_tile`, put sample names on the x-axis and bacteria class on
    the y-axis. Fill the tiles based on the abundance values.
    1. The variable `Depth` has 3 different values. Now make the heatmap into a faceted using `facet_grid` 

16. Now instead of using `ggplot` we will use another package for
    heatmaps, `pheatmap`. First install and load this package.
    1. Extract the columns with bacteria abundance from the original dataset, transpose the new matrix and transform the values with a `sqrt()`.

    2. The new matrix has samples as columns and bacterias as rows. Now use the column `Sample.name` in the original data.frame to set the column names in the new matrix.

    3. Create a heatmap of this new matrix using the function `pheatmap()`.  

    4. We might want to add some annotation to the plot. Create a data.frame with one column named `Depth` containing values from the column `Depth` in the original data.frame. Also set the rownames of your annotation data.frame to the values in the column `Sample.name`
    5. now make a new heatmap adding the column annotation using the `annotation_col` argument in `pheatmap()`.

### Principal Component Analysis (PCA)

17. Now we will do a PCA plot of the same data. To do that we need to
    have bacterias as columns and samples as rows, and still have the
    `sqrt`-transformation

    1. To start we need to calculate the principal components. This is done in a function called `prcomp()`. This function takes a numerical data frame as input. Calculate the prinicipal components for the numerical columns in the data using the `prcomp()` function. Store them in a variable called `pc`.

    2. Plot your pc variable with the plot function. Set type="l". This plots the variances of the principal components. You can see that the variance is large for the first PC and decreases for every PC.

18. Your pc variable contains a lot of information. It is neither a
vector, a data frame, a matrix or any of the other classes we have seen
so far.

    1. Write `class(pc)` in your console to find out which class pc belongs to.

    2. Write `names(pc) in your console to find out what pc contains.

19. The prinicpal components are found in the matrix `pc$x`. We can plot
    them in a score plot.

    1.  Take a look at the matrix pc$x using `head()` to find out how
        the principal components are stored.
    2.  Next, convert the matrix `pc$x` into a `data.frame`.
    3.  Then use this `data.frame` to create a scatter plot, with `PC1`
        on the x-axis and `PC2` on the y-axis, using `ggplot()`
    4.  To be able to distinguish the different depths, add the col
        aestetic with the `mine.data$Depth` vector as input, you might
        need to convert the vector into a factor.

20. Change the theme of the PCA plot to the black and white theme

***
### Next: [If you have time](https://github.com/bcfgothenburg/VT20/wiki/Visualization-VI:-If-you-have-time)
### Previous: [Barplots & boxplots](https://github.com/bcfgothenburg/VT20/wiki/Visualization-III:-barplots-and-boxplots) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 
