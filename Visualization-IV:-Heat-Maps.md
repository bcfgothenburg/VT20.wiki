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
