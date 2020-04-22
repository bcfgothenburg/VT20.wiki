In this part you will learn how to tidy the output from statistical tests using the `broom` package. Make sure you have loaded the `tidyverse` and `broom` packages before you start. We will be using the preloaded dataset `mtcars`.

### Excercises

**E1)** Take a quick look at how the dataset looks by typing `head(mtcars)` and `?mtcars` in the R console.

**E2)** Execute a t.test that tests if there is a difference in fuel consumption between transmission types by filling in the blanks

```
t.test(... ~ ..., data=mtcars)
```

Run same line of code as above with the only modification that you pipe it to the `tidy` function

```
t.test(... ~ ..., data=mtcars) %>% tidy
```

Notice how tidy the output is. The result is a tibble (tidyverse data frame) from which you can extract the information you need. For example, extracting the p-value could be done as

```
t.test(... ~ ..., data=mtcars) %>% tidy %>% pull(p.value)
```


**E3)** Repeat E2 and execute a non-parametric wilcoxon rank-sum test instead of the t-test. Just replace the `t.test` with `wilcox.test` in E2. 

**E4)** How does engine size affect the fuel consumption? Run a linear regression between engine size (displacement) and the fuel consumption and pipe it to the `tidy` function

```
lm(... ~ ..., data=mtcars) %>% tidy
```

If you only want the term, estimate and p-value columns you can pipe it further to the `select` command and select precisely those columns

```
lm(... ~ ..., data=mtcars) %>% tidy %>% select(term, estimate, p.value)
```

What does the slope tell you? Is the relationship as you expected?

**E5)** Pipe the output from the `lm` function to the `glance` function

```
lm(... ~ ..., data=mtcars) %>% glance
```

and to the `augment` function

```
lm(... ~ ..., data=mtcars) %>% augment
```

Read the help pages by typing `?glance.lm` and `?augment.lm` in the R console in case you want to know what you are looking at.

**Take home message**: The functions from the `broom` package transforms the output from a statistical test to a standardized format which is easy to deal with. The help pages for packages, functions and datasets are so helpful that they are used on a daily basis by most of us.

***
### Next: [Tidyverse: Vizualisation](https://github.com/bcfgothenburg/VT20/wiki/R-Tidy-IV:-Vizualisation) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 

_Developed by Jari Martikainen (2020)_