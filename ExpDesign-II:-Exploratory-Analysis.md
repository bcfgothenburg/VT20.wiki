
1.  During this exercise we will work with the data set `iris`. This is
    a data frame that is already installed and loaded into R. Spend a
    few minutes to get familiar with the `iris` data set using the
    `str()` function and the `summary()` function.

### One dimensional summary plots

#### Histograms

A very easy alternative to check the distribution of your data is using
a histogram. The `hist()` function takes a vector and computes a
histogram of it.

2.  Draw a histogram of the variable `Sepal.Width` from the `iris` data
    frame.

#### Density Plots

Instead of looking at histograms we can calculate the density function
for a vector and plot it.

3.  The density is calculated using the function `density()`. Calculate
    this for all four numeric vectors in the Iris data frame and store
    them into the variables SW for Sepal Width, SL for Sepal Length, PW
    for Petal Width and PL for Petal Length:

``` r
SW <- density(iris$Sepal.Width)
SL <- ...
PW <- ...
PL <- ...   
```

4.  Plot the density function SW using the plot function. Also add the
    arguments
    1.  `type = "l"` to plot the density as a line,
    2.  `xlim = c(0,10)` to be able to fit in also the other density
        functions,
    3.  `xlab=""` to not get a label under the x-axis.

5.  Add the density functions SL, PW and PL to the same plot using the
    `points()` function together with the `type="l"` argument. You can
    also use the col argument to give the different lines different
    colors.
