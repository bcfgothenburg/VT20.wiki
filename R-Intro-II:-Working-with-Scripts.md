1. Open a new R script (File->New file->R script) and save it in a suitable folder. It is a good idea to save it using an “.R” ending, so you know that it is R code in the file. Also, using spaces in file names may cause you trouble later on, so try to use “_” instead. 

    All code you want to save should be written into scripts like this or, as we will see later, into other types of R files. Then you can go back later on to see what you did. In a script you can use `#` to write comments to your code. Commenting your code will make it easier to read or to remember what the code does. Anything written on a line after `#` will be disregarded when running the code.

2. Type the same simple expression as before (e.g. 1+2) into your new file. You can run a line by placing the cursor on the line and then 
    1. either click the “Run” button in the top left corner of the editor, 
    2. or press `Ctrl+Enter` (in Rstudio) 
    3. or press `Ctrl+R` (in RGui).

3. Assign the expression to a variable called `my_expr` and run the code again

4. On a new line use the `print()` function with the variable `my_expr`  as argument to print the value of your new variable in the console.

   The `print()`  function is used if you run your entire script from a different location or a from a different script. We will see more of that later.

5. What happens if you put citation marks around the name of the variable in the `print()` function?

6. Save the script and then run the entire script. You can do this by 
    1. marking all code (using the pointer or `Ctrl+A`) and press `Ctrl+Enter`, `Ctrl+R` or the run button
    2. pressing the “Source” button in the top right of the editor, which runs the entire script
    3. Using the `source()` function in a different script, with the script you want to run as argument (including the path to where it is stored), e.g: `source("C:/My_R_Scripts/My_script.R")`. This is the case where the `print()` function will be needed (without it nothing will be printed in the console).



***
### Next: [Working with R Notebooks](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-II:-Working-with-R-Notebooks) 
### Previous: [Getting Started](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-I:-Getting-Started)  
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 