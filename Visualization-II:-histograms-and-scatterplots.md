## Histograms

1.  The `PimaIndians2` data set has nine columns, Use the `ggplot()`
    function with only the column `glucose` as input and make a histogram. Which geom do you
    need to make a histogram? 
    1. make another histogram where you color the bars by diabetes status (using the aes `fill`). Within the `geom` for histogram, specify `alpha=0.3`, what happens when you do this?
    2. next, instead of a histogram, make a density plot using `geom_density`, use the same setting for `alpha`.


## Scatterplots

2. Now make a scatterplot with `ggplot`, give the `aes()` function two vectors as argument instead: `glucose` on the x-axis and `pressure` on the y-axis.

3. The plot function uses the column names from the data frame as labels for the axis. Usually you want to write something that is more informative here. Add the arguments `xlab` and `ylab` to your plot code, to set the labels to "Plasma Glucose Concentration" and "Diastolic blood pressure(mm Hg)" instead.

4. You can also add a title to the plot using the `ggtitle` layer. Add the layer `ggtitle()` to your plot code, to give your plot the header: "Scatter plot of Pima Indians data".

5. Next, color the points by if the subjects have diabetes or not.
    1. Now instead of color by diabetes status, make the plot with facets 

***
### Next: [Barplots & boxplots](https://github.com/bcfgothenburg/VT20/wiki/Visualization-III:-barplots-and-boxplots) 
### Prev: [ggplot basics](https://github.com/bcfgothenburg/VT20/wiki/Visualization-I:-ggplot-basics) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 