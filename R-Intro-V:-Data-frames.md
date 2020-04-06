1. We will continue with the vectors `type` and `measure` from the previous task. In a new code chunk: Create a data frame called `mydata` with these two vectors as columns. You can use the function `data.frame()`. 

2. Use the functions 
    1. `head()`,
    2. `tail()`, 
    3. `summary()`, 
    4. and `dim()`

    to look at the data frame. 

3. Now, let’s say that we are only interested in sample type `a`. Look at the column called `type` using the dollar sign `$`.

4. Use the `==` operator to find out which of the elements in this column that have the value `a`. Type 
    ```
    mydata$type == "a"
    ```

    What you got is a vector of _logical_ values. 

5. Use the `which()` function with the expression above as argument. This will give you a vector with the positions of the type vector that equals `a`. Assign the vector of positions to a variable that you call `pos`

6. Use square brackets to extract a subset of the data frame that contains type `a` (i.e the row numbers in `pos`). Inside the square brackets you first tell which rows, then which columns you want to see. Remember from the lecture that an empty space means that all should be used. 

7. Assign the subset to a variable called `mydata_out`.


***
### Next: [Reading and writing text files](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-VI:-Reading-and-writing-text-files) 
### Previous: [Factors](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-IV:-Factors)  
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 