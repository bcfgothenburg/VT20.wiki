## Power and Sample Size

For the power analysis we need the R package `pwr`, and for calculating
the effect size we need the package `effsize`. Install and load these 2
packages. In this part we will revisit the dataset `ToothGrowth` from
the demo.

1.  For the dataset `ToothGrowth`, we have two supplements. If we want
    to statistically compare the two supplements we would perform a
    t-test. Now we will use this dataset to calculate effect size and
    power of this dataset.
    1.  Use the data to calculate the **Cohen’s d** (cohen.d),
    2.  then use the calculated effect size and the sample sizes of the
        dataset to calculate the power of a t-test. What is the power at
        this sample size?

2.  If we assume the same effect size and significance level are the
    same, how large samples are needed to obtain 80 % power?

3.  We could also do an analysis with ANOVA comparing the different
    doses. For ANOVA the formula for calculating the effect size is `f =
    sqrt(ssb/(sst - ssb))`. This can also be calculated using the
    function `ES.anova.oneway()` in the package `powerAnalysis`, install
    that package and run the below code:

``` r
tmp<-data.frame(x=ToothGrowth$len[ToothGrowth$dose==0.5],
                y=ToothGrowth$len[ToothGrowth$dose==1],
                z=ToothGrowth$len[ToothGrowth$dose==2])
library(powerAnalysis)
ES.anova.oneway(data=tmp)
```

4.  Use the effect size you just calculated together with the observed
    sample size and calculate the power of the oneway anova, assuming a
    significance level of 0.01.

5.  How large groups would you need for power=85 %?

### Chi-square test

6.  For this test we used the dataset `survey` in the package `MASS`. We
    can do a Chisquare test testing for association between the
    variables `Exer` and `Sex`.
    1.  First calculate the cell counts of the different combinations of
        these two variables using the function `table()`.
    2.  To calculate the effect size for this test you first need to
        have the cell proportions instead of counts. How would you do
        that?

7.  Next, calculate the effect size using the function `ESw2()`, and use
    this value as input for calculating the power for the chisquare
    test. Use significance level 0.05. How many degrees of freedom do we have in this case?

8.  How many samples would you need for a 80 % power?

### If you have time

9.  We can also calculate power for a Linear Regression model. Below is
    a summary of a Linear regression of the `PimaIndiansDiabetes`
    dataset. Here the effect size is \`f2=R<sup>2/(1-R</sup>2).
    
    1.  Look at the summary of these results and calculate `f2`
    2.  Use the `f2` value and calculate the power for this analysis.
        The parameters `u` and `v` can also be found from the below
        summary

```
    ## 
    ## Call:
    ## lm(formula = pressure ~ insulin, data = PimaIndiansDiabetes)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -67.914  -6.005   2.086  10.086  54.086 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) 67.913519   0.846905  80.190   <2e-16 ***
    ## insulin      0.014937   0.006044   2.471   0.0137 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 19.29 on 766 degrees of freedom
    ## Multiple R-squared:  0.007909,   Adjusted R-squared:  0.006614 
    ## F-statistic: 6.107 on 1 and 766 DF,  p-value: 0.01368
```

10. How many samples would be needed to get a power of 80 %?


***
### Prev: [Multiple Testing](https://github.com/bcfgothenburg/VT20/wiki/ExpDesign-III:-MultTest) 
### Home: Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 