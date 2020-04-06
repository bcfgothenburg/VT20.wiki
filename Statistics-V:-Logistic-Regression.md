In the previous part we had a continuous response variable. Here we will instead consider the binary outcome variable `diabetes`.

For binary outcome we can use logistic regression which can be performed using the `glm()` function in R. The abbrevation *glm* stands for *generalized linear models* and as the name indicates, this function can do many different regressions. You need to specify the `family` argument to tell R which type of data you have. The default is `family="gaussian"` which is the same as a linear regression using `lm()`. To make a logistic regression you need to set `family="binomial"`. Have a look at the help file for `glm()` to see other options for `family`.

 
1. Perform a Logistic regression with diabetes as dependent variable and glucose as independent variable. Store your `glm` object in a variable named `mod.g1`.

2. Does glucose have a significant association to diabetes status? Use the function `summary` to check this.

3. Now make a new logistic regression where you also add `mass` and `age` to the previous model. Store your new model in an object named `mod.g2` like this `mod.g2<-glm(...)`. 

You can use a likelihood ratio test to test if the updated model is significantly better than the previous one. This is done by giving the two fitted models as argument to the `anova()` function, i.e. `anova(m1, m2, test="LRT")`.

4. Make a logistic regression with all variables as predictors. For this you write the formula as `diabetes ~ .`. Name this new model `mod.g3`. Which variables are significant? 

5. Compare all 3 models with `anova()`. The p-value for model 3 corresponds to the test if model 3 is better than model 2 as you will see if you use the `anova()` with only model 2 and 3.


***
### Next: [Survival Analysis](https://github.com/bcfgothenburg/VT20/wiki/Statistics-VI:-Survival-Analysis)
### Prev: [Linear Regression](https://github.com/bcfgothenburg/VT20/wiki/Statistics-IV:-Linear-Regression) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 