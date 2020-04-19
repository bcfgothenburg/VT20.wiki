Data wrangling with tidyverse

## Background - Tidyverse
Tidyverse is a powerful set of tools used for data manipulation and visualization, including tools like dplyr and ggplot2. 
dplyr is used to manipulate data by filtering, sorting, and summarizing a dataset.

## Background - Data preparation and preprocessing
Data preparation and preprocessing is done to prepare data for further analytics/visualization.
Majority of the time is spent on this rather than analytics (about 50-80% of the time).
Tidy data makes data manipulation, modelling and visualization easier.
Tidying your data means storing it in a consistent form. When your data is tidy, each column is a variable, and each row is an observation. 
Once you have tidy data, a common first step is to transform it. 
Transformation includes narrowing in on observations of interest (data from a certain year, all cars with a certain color), 
creating new variables that are functions of existing variables (like computing BMI from height and weight), and calculating summary statistics (like counts or means). Together, tidying and transforming are called wrangling.

## dplyr basics
Tidyverse piping `%>%`,
`dplyr::%>%`,passes object on left hand side as first argument (or . argument) of function on righthand side
"Piping" with `%>%` makes code more readable, e.g.
```
iris %>%
  group_by(Species) %>%
  summarise(avg = mean(Sepal.Width)) %>%
  arrange(avg)
```
This can be interpreted as use dataset iris, group it on Species, use the summarise function to calculate the mean Sepal Width (variable avg) and arrange/sort it on the new variable avg. 

dplyr is used for data manipulation - more info at https://dplyr.tidyverse.org/.
```
mutate() adds new variables that are functions of existing variables
select() picks variables based on their names.
filter() picks cases based on their values.
summarise() reduces multiple values down to a single summary.
arrange() changes the ordering of the rows.
```
These all combine naturally with `group_by()` which allows you to perform any operation “by group”.

If you need help just use the help function or simply `?`, i.e. `?mutate`. By scrolling down to the examples for the functions you have a good way to learn how to use the funcions.

So lets start the first data wrangling with tidyverse excersise!

Good Luck\!

## Tidyverse: get started
First install and load the tidyverse package if you haven't yet.
```
install.packages("tidyverse")
library(tidyverse)
install.packages("broom")
library(broom)
```

Let`s get started!

E1. Get to know the data in the dataset mtcars by using the following code
```
?mtcars
head(mtcars)
summary(mtcars) base R way
tidy(mtcars) broom/tiverse way
```

**E2)** Use the `filter` function to select all cars with 6 cylinders (variable cyl) in the dataset mtcars. HINT: use `?filter` to see an example.

**E3)** Use the `filter` function to select all cars with 6 cylinders (variable cyl) that can drive more than 20 miles per gallon (variable mpg) in the dataset mtcars.

**E4)** Use the `select` function to select variable cyl and gear in the dataset mtcars. HINT: use `?select` to see an example.

**E5)** Use the `select` function to select the first five variables and the last in the dataset mtcars. HINT: use `:` to select all variables between two variables.

**E6)** Use the `mutate` function to create a new variable called mpg_hp_ratio which is the ratio of mpg and hp in the dataset mtcars. HINT: use `?mutate` to see an example.

**E7)** Use the `mutate` function to convert variable am (automatic or manual gearbox) to a factor in the dataset mtcars and sort the dataset on horsepower (variable hp) with highest values first. HINT: use `?arrange` to see an example.

**E8)** Use the `group_by` and `summarise` functions to calculate the mean horsepower (variable hp) grouped by number of cylinders (variable cyl) in the dataset mtcars. HINT: use `?group_by` and `?summarise` to see examples.

**E9)** Combine what you have learned in the last exercise: Use the `mutate` function to create a new variable called mpg_hp_ratio which is the ratio of mpg and hp in the dataset mtcars
Use the `group_by` and `summarise` functions to calculate the mean ratio of mpg and hp (variable mpg_hp_ratio) grouped by number of cylinders (variable cyl) and also create a new variable n for the number of cases in each group. Hint use `?n()`.
Lastly use the `filter` function to select the cases with mean mpg_hp_ratio above 0.15 and n `>` 10.
What do you have left?

 
Good Luck\!
***
### Next: [Tidyverse: More-Data-management](https://github.com/bcfgothenburg/VT20/wiki/R-Tidy-II:-More-Data-management) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming)

_Developed by Björn Andersson (2020)_