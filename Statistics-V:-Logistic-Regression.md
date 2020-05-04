In the previous part we had a continuous response variable. Here we will instead consider the binary outcome variable `diabetes`.

For binary outcome we can use logistic regression which can be performed using the `glm()` function in R. The abbrevation *glm* stands for *generalized linear models* and as the name indicates, this function can do many different regressions. You need to specify the `family` argument to tell R which type of data you have. The default is `family="gaussian"` which is the same as a linear regression using `lm()`. To make a logistic regression you need to set `family="binomial"`. Have a look at the help file for `glm()` to see other options for `family`.

 
1. Perform a Logistic regression with diabetes as dependent variable and glucose as independent variable. Store your `glm` object in a variable named `mod.g1`.

2. Does glucose have a significant association to diabetes status? Use the function `summary` to check this.

3. Now make a new logistic regression where you also add `mass` and `age` to the previous model. Store your new model in an object named `mod.g2` like this `mod.g2<-glm(...)`. 

You can use a likelihood ratio test to test if the updated model is significantly better than the previous one. This is done by giving the two fitted models as argument to the `anova()` function, i.e. `anova(m1, m2, test="LRT")`.

4. Use the `anova()` function to test if `mod.g2` is significantly better than `mod.g1`.

The output from the `glm()` function gives effect estimates of log odds. Often we prefer to talk about odds ratio. Log odds can be translated to odds ratios as the exponent of log odds. To tranlate the output from the `glm()` function into odds ratios and confidence intervals we can use a function called `tidy()` in the `broom` package. 

5. Install and load the `broom` package.

6. Open the help file for `tidy()`. You probably need to search for `tidy.glm` as the `tidy()` functions can be applied to outputs from many other statistical functions. You will see that the first argument is a `glm` object. That is the results from the `glm()` function i.e. one of your `mod.g1` or `mod.g2`. To get odds ratios you need to set the `exponentiate` argument to `TRUE`. If you want to calculate the confidence intervals, you need to set the `conf.int` argument to `TRUE` as well.

7. Calculate odds ratios and confidence intervals for your `mod.g2` using the `tidy()` function.



***
### Next: [Survival Analysis](https://github.com/bcfgothenburg/VT20/wiki/Statistics-VI:-Survival-Analysis)
### Prev: [Linear Regression](https://github.com/bcfgothenburg/VT20/wiki/Statistics-IV:-Linear-Regression) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 