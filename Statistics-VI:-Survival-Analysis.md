In survival analysis we want to find variables associated with the time to some event (i.e. death, disease ocurrence etc.). We can use Kaplan-Meier curves to compare survival curves between groups and we can use Proportional Hazards Regression (also known as Cox Regression) to test for association with survival time. 

Here we will be using the R package `survival`, and a dataset that comes with
that package.

1. Install the `survival` package.

2. Take a look at the dataset `ovarian` with the functions `head`, `str`
and `summary`.

3. The variables `resid.ds`, `rx` and `ecog.ps` are binary variables, but
they are stored as numeric (1/2). For the values to make sense we will
recode them to factors. `rx` contains information of which treatment the
patient had. Change them to factors with

``` r
ovarian$rx <- factor(ovarian$rx, 
                     levels = c("1", "2"), 
                     labels = c("A", "B"))
```

Similarly change:

  - `resid.ds` (regression of tumors) 1 -> no and
    2 -> yes
  - `ecog.ps` (patients´ performance) 1 -> good and
    2 -> bad


4. Use the `summary()` function on the data frame again to see the difference you created.

5. The variable `futime` contains the survival times for the patients and `fustat` information about event(1 = event, 0 = censored). We will need to combine these two variables into a survival object using the `Surv()` function with time and event variable as arguments (note that `Surv` is spelled with capital S). Store this object in a variable named `surv_object`.
