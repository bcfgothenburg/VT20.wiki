# ggplot2
The creator of `ggplot2` describes `ggplot2` as

> ggplot2 is a system for declaratively creating graphics, based on The Grammar of Graphics. You provide the data, tell ggplot2 how to map variables to aesthetics, what graphical primitives to use, and it takes care of the details.

In this part you learn how to create some simple plots using `ggplot2`. Start by loading the `tidyverse` and `broom` package by using the `library` function. 

### Excercises

**E1)** Take a look at the pre-loaded dataset `mpg` by using the `head` function and the `str` function. How many observations and variables does mpg contain?

**E2)** Type `?mpg` in the R console to open its help page. What does the variables `drv` and `hwy` stand for?


**E3)** Compute the mean and median highway miles per gallon for the three different drive train types by filling in the dots below:

```
mpg %>%
   group_by(...) %>%
   summarise(mean_mpg = mean(...), median = median(hwy))
```


Does it look like the fuel consumptions differs between the drive train types?

**E4)** Create a boxplot that displays the drive train type vs highway miles per gallon by filling in the blanks:

```
mpg %>%
    ggplot(aes(x=..., y=hwy)) +
    geom_boxplot()
```

Does the plot agree with what you saw when you computed the means in E3?

**E5)** Create a scatter plot of engine displacement vs highway miles per gallon:

```
mpg %>%
    ggplot(aes(x=..., y=hwy)) +
    geom_point()
```

**E6)** Run a linear regression between engine displacement and highway miles per gallon using the `lm` function and store the results in the variable `lfit` 

```
lfit <- lm(hwy ~ ..., data=mpg)
```

Load the package `broom` using the `library` function.

**E7)** Apply the `tidy` function to the `lfit` object with the argument `conf.int=TRUE` and store it in the variable `td.lmfit`. Compare the output when you type `lfit`, `summary(lfit)` and `td.lmfit` fit in the R console. Note that the `td.lmfit` is a data frame from which you can easily extract the information you want.

**E8)** `td.lmfit$estimate` contains the intercept and slope of the trend line. We can add a layer with the trend line to the previous scatter plot using the `geom_abline` function:

```
mpg %>%
    ggplot(aes(x=displ, y=hwy)) +
    geom_point() +
    geom_abline(intercept=td.lmfit$estimate[1], slope=td.lmfit$estimate[2], col="blue")
```

We can also add a trend line by letting ggplot perform the linear fit under the hood by using the `geom_smooth()` layer function with the argument `method="lm"` 

```
mpg %>%
    ggplot(aes(x=displ, y=hwy)) +
    geom_point() +
    geom_smooth(method="lm")
```

Can you figure out what argument to `geom_smooth` is used to enable/disable the confidence interval? Hint: type `?geom_smooth` and read the help page.

### Further reading
Learn more at [https://r4ds.had.co.nz/data-visualisation.html](https://r4ds.had.co.nz/data-visualisation.html)

***

### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 

_Developed by Jari Martikainen (2020)_