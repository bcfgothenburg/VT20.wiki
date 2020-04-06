### Dataset

Here, we will use the built-in R data set named `ToothGrowth`. “The
response is the length of odontoblasts (cells responsible for tooth
growth) in 60 guinea pigs. Each animal received one of three dose levels
of vitamin C (0.5, 1, and 2 mg/day) by one of two delivery methods,
orange juice or ascorbic acid (a form of vitamin C and coded as VC).”

1. Start by assigning the object `ToothGrowth` to a new variable called
`my_data`

### Examine the data

2. Create a histogram of the length variable `len` in the data frame `my_data` to
see how the data is distributed. Also create a qqplot comparing `len` with a normal distribution. 

### Check normality

3. Use the `shapiro.test()` function to test if the variable `len` is normal distributed. The null hypothesis in this test is that data is normally distributed. If you can't reject the hypothesis you can assume it's normally distributed for further tests. Is it suitable to assume normal distribution when you analyze this
dataset?

### Visualize Data

We are going to compare the length of odontoblasts in guinea pigs which had their vitamin C delivered by orange juice (OJ) to those which had their vitamin C from ascorbic acid (VC). That is, we want to see if the variable `len` depends on the variable `supp`. We can write the relation as an R formula: `my_data$len ~ my_data$supp`.



4. Using the formula above and the `boxplot()` function, create a boxplot of the length variable `len` split into groups according to the supplement type `supp`

### Two sample test

5. Based on the result of your previous check of normality choose to make
either a t-test or a wilcoxon test. Test if the length of odotoblasts are equal for both supplements OJ and VC. If you select a t-test, first check if you can assume equal variances using the `var.test()` function before you perform your test.

   Hint: You can use the formula `my_data$len ~ my_data$supp` within the test function.

***
### Next: [ANOVA](https://github.com/bcfgothenburg/VT19/wiki/Statistics-II:-ANOVA) 
### Home: [R programming fundamentals](https://github.com/bcfgothenburg/VT19/wiki/R-programming-fundamentals) 