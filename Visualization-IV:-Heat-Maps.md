### Heatmaps

1. In this exercise we will use another dataset. The code below will
    create a folder called `data`, and download the dataset to that
    folder.

``` r
dir.create("data")
 
download.file(url = "https://tinyurl.com/mine-data-csv", 
              destfile = "data/mine-data.csv")
```

2. read the data into R using a suitable function. Check the properties
    of the datasets using e.g. `str()`.

3. Next, we will use the function `pivot_longer()`, included in the
    `tidyr` package (and hence also the `tidyverse` package), to change
    the format of the dataset from a wide to a long format. Instead of
    one column for each bacteria, we want one column with bacteria name
    and one column with the values of each measurement. Check the R help or online resources for information on how this function is used.

4. Now we will make a heatmap using `ggplot`. For this we use the geom
    `geom_tile`, put sample names on the x-axis and bacteria class on
    the y-axis. Fill the tiles based on the abundance values.
    1. The variable `Depth` has 3 different values. Now make the heatmap into a faceted using `facet_grid` 
    2. In the faceted heatmap you see that you have some empty columns, because those don't have values in those groups. One way of only showing the columns that contain values is to add the parameters `scales = "free", space="free"` to the `facet_grid()` layer.
    3. Make a transformation of the Abundance values by taking the square root, using the function `sqrt()`. Repeat the heatmap above by using the transformed values instead. 
    4. Now also add the color scale in the heatmap using `scale_fill_gradient()`, define the parameters `low = "#FFFFFF", high = "#012345"` so the low values will be white and the high values will be dark blue.

5. Now instead of using `ggplot` we will use another package for heatmaps, `pheatmap`. First install and load this package.
    1. Extract the columns with bacteria abundance from the original dataset, transpose the new matrix and transform the values with a `sqrt()`.

    2. The new matrix has samples as columns and bacterias as rows. Now use the column `Sample.name` in the original data.frame to set the column names in the new matrix.

    3. Create a heatmap of this new matrix using the function `pheatmap()`.  

    4. We might want to add some annotation to the plot. Create a data.frame with one column named `Depth` containing values from the column `Depth` in the original data.frame. Also set the rownames of your annotation data.frame to the values in the column `Sample.name`
    5. now make a new heatmap adding the column annotation using the `annotation_col` argument in `pheatmap()`.


***
### Next: [Principal Component Analysis (PCA)](https://github.com/bcfgothenburg/VT20/wiki/Visualization-V:-PCA) 
### Previous: [Barplots & boxplots](https://github.com/bcfgothenburg/VT20/wiki/Visualization-III:-barplots-and-boxplots) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 
