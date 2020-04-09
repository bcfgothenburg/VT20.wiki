### gganimate

#### packages

`gganimate` extends the grammar of graphics as implemented by ggplot2 to
include animated graphics. For this exercise we will use the dataset in
the r package `gapminder`. Install and load both packages.

In order to render the animations you also need the package `gifski`,
this is a Github package. So if you have not already done so, you need
to:

  * Install [Rtools](https://cran.r-project.org/bin/windows/Rtools/) (if you're using Windows) 
  * or Xcode from Mac App Store if you're using Mac OS
  * Install a compiler and various development libraries if you're using Linux

Then install the R package `devtools` followed by installing and loading `gifski`

``` r
devtools::install_github("r-rust/gifski")
```

21. Have a look at the dataset so you know what it contains.

22. Make a ggplot with
      - `GDP per capita` on the x-axis
      - `life expectacy` on the y-axis
      - point size by population
      - facet them by continent and year
