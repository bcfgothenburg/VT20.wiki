Here we continue with the same dataset as in the previous part. Above we
compared the two types of supplements. Here we will instead compare the
different doses.

1. Make a boxplot of the variable `len` in the dataframe `my_data`, use the variable `dose` as grouping variable.


### One-way ANOVA

2.  We are going to make a one-way anova with `dose` as independent variable. Since `dose` is a numerical variable we need to specify to the ANOVA function that it should be a factor variable. This can be done within the formula: `len ~ factor(dose)`.

    Use the `aov()` function to do the ANOVA and assign the results into a variable. Use the `summary()` function to look at the results.   

3. Is there a significant difference between on tooth length based on the dose?

### Two-way ANOVA

4. Now add the `supp` variable to the model in the ANOVA to make it a 2-way ANOVA. What do you observe now? 

5. Next, we will also add an interaction between supplement type and dose
in the ANOVA. Is there a significant interaction between the dose and the supplement type?

### Post ANOVA

From the ANOVA above we know that there is a difference in odotoblast length based on the dose and the supplement type. The significant interaction indicates that the associations might differ between the groups. From the ANOVA we can't determine where the possible difference occurs.
  
6. Make posthoc t-tests comparing the two supplements for each of the three
doses. **Use these results to explain why you did not get a significant t-test
in the beginning, but a significance of supp in the 2-way anova**

   Hint: An easy way to test subsets of a data is to use the `filter` command in the `dplyr` package: 

   ```
   t.test(..... %>% filter(dose==...))
   ```


7. Make a boxplot visualizing the variable `len` on the y axis, and both the variables `supp` and `dose` on the x-axis. To do this you need to write an interaction formula in the `boxplot` function similar to the one used when you did the two-way anova. Note that it makes a difference which variable you start with i.e. `dose*supp` does not give the same plot as `supp*dose`. 



***
### Next: [Contingency tables](https://github.com/bcfgothenburg/VT20/wiki/Statistics-III:-Contingency-tables) 
### Prev: [Tests comparing two groups](https://github.com/bcfgothenburg/VT20/wiki/Statistics-I:-Tests-comparing-two-groups) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 