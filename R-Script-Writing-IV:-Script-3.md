We will now create one script that uses our function `myzscore()` to calculate the standardized values of the variables in the example data.

1. Open a new R script or if you prefer, an R Notebook. Set the working directory to the same as in your first script. Read in the same data as in your first script.

2. To be able to use your home made function you need to load it in this script. This can be done using the function `source()` with your function script as input. The `source()` function takes a file as argument and will run the code and parse the information from the file to the current R session. Use `source`to load your own function.

Since we now have a function that can calculate the standardized values as we want them, we can use a different function called `apply()` to apply our function to one of the margins of the data frame where we have our data. 

The `apply()` function takes for example a data frame or matrix as first argument. The second argument is called MARGIN and defines which direction the calculations should be performed. If you set MARGIN=1 for a matrix/data frame, `apply()` will do the calculations per row, and if you set MARGIN=2 the calculations are done per column. The third argument to `apply()` is the name of the function to use. 

3. Use `apply()` to calculate standardize values of the variables in the original data. Note that 
    1. You should **only** give the columns that contains variables, not the ID column, as input. 
    2. Calculations should be performed by column, since we have variables in columns and samples in rows. 
    3. Give your own function `myzscore()` as the function input. 

    The output from `apply()` can be stored in a new matrix called `zdata`.

4. The new `zdata` will only contain variable columns but lack the ID column. Pick the ID column from the original data and use `cbind()` to add it as the **first** column in `zdata`.

5. You can use the same code as in the first script to translate the matrix `zdata` into a data frame and give it informative column names.

6. Write this `zdata` into a new file using `write.table()`. Use a different file name from what you did in the first script, the rest of the settings can be the same.

7. Remember to complement your code with useful comments and save your script.


***
### Next: [If you have time](https://github.com/bcfgothenburg/VT20/wiki/R-Script-Writing-V:-If-you-have-time) 
### Previous: [Script 2](https://github.com/bcfgothenburg/VT20/wiki/R-Script-Writing-III:-Script-2) 
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 

