First install and load the tidyverse package if you haven't yet. 
```
install.packages("tidyverse")
library(tidyverse)
install.packages("broom")
library(broom)
```

**E1)** Remove duplicated rows in your dataset using the `distinct` function
First create duplicated sample data by running `test_data <- rbind(mtcars, mtcars)` which binds two identical datasets together.
Check number if rows in the data frame by using the command `nrow` and remove the duplicated rows by using the `distinct` function and use `nrow` again to check it worked. HINT: use `?distinct` to see an example. 

**E2)** Missing values: first create some sample data.
```
df <- data.frame(A = c(2,NA,9,NA),                 
                 B = c(4,NA, 55,66),                 
                 C = c(3,44,1,22))
```
and run the `tidy` function from the broom package to get an overview of the dataset. Now replace all NAs with the median for variable A using `mutate` and `replace` function in R. HINT: use `?replace` to see an example. 
If you have time try do it for all variable using `mutate_all` function. Hint use `.`, which refers to all the columns to which the functions in `funs` are applied. 

**E3)** Count observation in a dataset: first count the observation in the dataset `mtcars` by using the `tally` function and thereafter the `count` function on the cyl variable and note the difference. HINT: use `?count`and `?tally` to see examples. 
Thereafter and count/tally to the dataset in the dataset mtcars by using the `add_tally` function and therafter the `add_count` function on the cyl variable and note the difference. HINT: use `?add_tally`and `?add_count` to see examples. 

**E4)** Counting unique values of a variable: use the `n_distinct` function to count the number of unique values for the cyl variable in the `mtcars` dataset. HINT: use `?n_distinct` to see an example. 

Good Luck\!
***
  
### Next: [Tidyverse: Statistics](https://github.com/bcfgothenburg/VT20/wiki/R-Tidy-III:-Statistics) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 

_Developed by Björn Andersson (2020)_