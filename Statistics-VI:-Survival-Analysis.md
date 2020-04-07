In survival analysis we want to find variables associated with the time to some event (i.e. death, disease ocurrence etc.). We can use Kaplan-Meier curves to compare survival curves between groups and we can use Proportional Hazards Regression (also known as Cox Regression) to test for association with survival time. 

Here we will be using the R package `survival`, and the dataset `ovarian` that comes with
that package. The dataset contains survival data from a randomised trial comparing two treatments for ovarian cancer. We are going to study if the two treatments have different effect on survival.

1. Install and load the `survival` package.

2. Open the help file for the dataset `ovarian` to see information about the content.

3. Load the ovarian data using `data(ovarian)` and use the functions `head`, `str` and `summary` on the dataset `ovarian` to get an idea about what we are working with. 

4. Find out how many patients are included in the data.

5. The variables `resid.ds`, `rx` and `ecog.ps` are binary variables, but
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


6. Use the `summary()` function on the data frame again to see the difference you created.

The variable `futime` contains the survival/follow-up times for the patients and `fustat` contains information about event (1 = event, 0 = censored). In survival analysis the follow-up time together with the event status is the response variable. To do the analyses we need to combine these two variables into a survival object that we can use as response variable in our analyses. The `Surv()` function with time and event variable as arguments creates such an object (note that `Surv` is spelled with capital S). 

7. Use the `Surv()` function with follow-up time and event as arguments. Store this object in a variable named `surv`.

8. A `+` behind survival times indicates censored data points. How many patients are censored?

A Kaplan Meier plot is good visualization of the survival in the two treatment groups. The Kaplan Meier plot function needs a fitted model to create the plot and we will use a function called `survfit()` to fit the model. Check the help on the `survfit()` function for details.

9. Fit a model with your `surv` variable as response and the treatment group from the `ovarian` data as predictor and store it as `mod.s1`.

10. Create a simple Kaplan Meier plot Using the `plot()` function with `mod.s1` as only argument.


11. To make more fancy Kaplan Meier plots, install and load the `survminer` package. This package has a function called `ggsurvplot` that makes Kaplan Meier plots.

12. Use the `ggsurvplot` function with the object `mod.s1` as first argument. Also add the arguments `data = ovarian` and `pval = TRUE`. Is there any significant difference in survival when comparing the two treatments?

With KM we can only look at one (factor) variable at the time. To study several variables effect on survival simultaneously we can use Cox Proportional hazard regression.

First make a new variable where we categorize the patients into young and old with:

```r
ovarian$age_group<-factor(ifelse(ovarian$age>=50, "old", "young"), 
                          levels = c("young", "old"))

```

13. Use the `coxph()` function to make a Cox regression. Let your `surv` object be response and add the predictors `rx`, `resid.ds`, `age_group` and `ecog.ps`. Save this into the variable `mod.s2`. Use the `summary()` function to look at the results. Hazard ratios and their confidence intervals are given as *exp(coef)*,  *lower .95* and *upper .95*. 

9. You can get a nice visualization of the results using the function `ggforest` with `mod.s2` as first argument and `data=ovarian` as additional argument. Was there any significant difference between the two treatment groups? 


***
### Prev: [Logistic Regression](https://github.com/bcfgothenburg/VT20/wiki/Statistics-V:-Logistic-Regression)  
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 
