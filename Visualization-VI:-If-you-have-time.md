### gganimate

`gganimate` extends the grammar of graphics as implemented by ggplot2 to
include animated graphics. For this exercise we will use the dataset in
the r package `gapminder`. Install and load both packages.

In order to render the animations you also need the package `gifski`,
this is a Github package. So if you have not already done so, you need
to:

  * Install [Rtools](https://cran.r-project.org/bin/windows/Rtools/) (if you're using Windows) 
  * or Xcode from Mac App Store if you're using Mac OS
  * Install a compiler and various development libraries if you're using Linux

Then install the R package `devtools` followed by

``` r
devtools::install_github("r-rust/gifski")
```
