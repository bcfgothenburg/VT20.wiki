We will use the same working directory and data as in the previous task. The mission is also the same, but we will now do it in a different way. 

Why? Using loops in R is often not recommended. In R, looping is quite inefficient and slow. Instead R can work simultaneously on multiple vectors at the same time which makes much faster calculations. 

Our second script will therefore be a function that calculates standardized values of a vector and our third script will use that function to standardize the entire data at once.

## Write your own function
1. Open a new R script file and save it as "myzscore.R". Since you will call this script from another script in the next step we recommend you to use an R *Script* and not an R *Notebook* for this part of the exercise.

2. Use the function `function()` to create your home made function `myzscore()`. All code that the function will run, should be written within curly brackets. Your function should take one vector called `x` as argument, and calculate the standardized values from it. You can copy your code from the previous script and adjust it so it standardizes `x` instead of `data[,i]`. Then use the `return()` function to define what your function should send back to you.

3. Save the script.

***
### Next: [Script 3](https://github.com/bcfgothenburg/VT20/wiki/R-Script-Writing-IV:-Script-3)
### Previous: [Script 1](https://github.com/bcfgothenburg/VT20/wiki/R-Script-Writing-II:-Script-1) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 