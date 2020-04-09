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

#### figures

21. Have a look at the dataset so you know what it contains.

22. Make a ggplot with
      - `GDP per capita` on the x-axis
      - `life expectacy` on the y-axis
      - point size by population
      - facet them by continent and year

    1. Change the x-axis so it has a log scale using ` scale_x_log10() `

    2. It would be nice to have some colors in the animation using the aes color, also in the `geom_point` layer add `alpha=0.7` for some transparancy and `show.legend = FALSE` to hide the color legend since there are so many countries.

23. We can see that something is happening over time, but this plot is
    not so easy to read. Instead we can use `gganimate` to see how it
    changes over time. Add the layer `transition_time()` with year as
    input. Also change the facet to using `facet_wrap` with only
    `continent` as variable for faceting. The animation will take some
    time to generate.

    1. Now you see how the GDP and life expectancy changes over time, but we don't see which frame corresponds to which year. To do that we can add a label doing that using `labs()`, use `title = 'Year: {frame_time}'`, and also change the labels for x-axis and y-axis to 'GDP per capita' and 'life expectancy', respectively.
    2. The points in figure are quite small, we could adjust the size range using `scale_size()`, make the range between say 5 and 15
    3. We could also specify a color scale manually. The `gapminder` package also includes a predefined color scale called `country_colors`. Specify this color scale using `scale_colour_manual()`


*** 
### Prev: [Principal Component Analysis (PCA)](https://github.com/bcfgothenburg/VT20/wiki/Visualization-V:-PCA) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 

