In this exercise you will write a script on you own with just the problem defined. You will work with data that you need to install from a github repository. This is data from school children. The data contains sex coded as "m" and "f", age in years and in months, height in Inches and weight in Lb.

To install the data package you need to run the following code in RStudio as **administrator**

``` r
install.packages("remotes")
remotes::install_github("wch/gcookbook")
```

To load the data you first need to load the package with this code

``` r
library("gcookbook")
```

The data is then stored under the variable `heightweight`.


### Your task:

Calculate the mean Body Mass Index (BMI) in kg/m^2, for males and females separately in the given set of school children.

1. Write pseudocode to solve the problem

2. Translate the pseudocode to R code

3. Run your code and solve possible errors
 

***
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 
### Previous: [Script 3](https://github.com/bcfgothenburg/VT20/wiki/R-Script-Writing-III:-Script-3) 



