In this part you will learn how to tidy the output from statistical tests using the `broom` package. Make sure you have loaded the `tidyverse` and `broom` packages before you start. We will be using the preloaded dataset `mtcars`.

### Excercises

**E1)** Take a quick look at how the dataset looks by typing `head(mtcars)` and `?mtcars` in the R console.

**E2)** Execute a t.test that tests if there is a difference in fuel consumption between transmission types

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


**E3)** Repeat E2 and execute a non-parametric wilcoxon signed test instead of the t-test. Just replace the `t.test` with `wilcox.test` in E2. 

***
### Next: [Tidyverse: Vizualisation](https://github.com/bcfgothenburg/VT20/wiki/R-Tidy-IV:-Vizualisation) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 

_Developed by Jari Martikainen (2020)_