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
### Prev: [Heat Maps](https://github.com/bcfgothenburg/VT20/wiki/Visualization-IV:-Heat-Maps) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 
