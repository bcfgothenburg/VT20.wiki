Here we will use the datset `survey` which is found in the package `MASS`, this dataset contains some
categorical and some numeric variables.

We will examine if there is any association between frequency of
exercise (the column `Exer`) and gender (the column `Sex`). 

1. Load the package `MASS`.

2. To get an overview of the data, create a cross table with the two variables using `table()` function. You should get a table similar to the one below (but of course with the number of observations filled in):

|   |Female|Male|
|---|---|---|
|Freq| | |
|None| | |
|Some| | |

 
3. Test if there is an association between exercise and gender using a Chi-square test (`chisq.test`). The null hypothesis is that the two variables are independent, can you reject that?

4. Make a Fisher Exact test with the same variables. Compare the p-value with the result from the Chi-square test.

***
### Next: [Linear Regression](https://github.com/bcfgothenburg/VT20/wiki/Statistics-IV:-Linear-Regression) 
### Prev: [ANOVA](https://github.com/bcfgothenburg/VT20/wiki/Statistics-II:-ANOVA)  
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 