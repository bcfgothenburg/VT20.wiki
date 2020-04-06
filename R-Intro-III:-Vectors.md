1. In your notebook, insert a new R code chunk where you create a vector with the numbers 1, 2, … , 10 and assign it to the variable `x`.  

2. Select the five first elements in `x` and assign them to the variable `x1`. 

3. Select the five last elements in x and assign them to the variable `x2`.

4. Calculate the sum of `x1` and `x2`. What did you get?

5. Now repeat the three steps above but take the three first elements and the seven last elements. Calculate the sum of these two vectors. What did you get now?

    Here is a warning! You can take sums of vectors of different length and get a result. The shorter vector will be recycled until the end of the longer vector. If you’re lucky you get a warning but always check the results so you got what you expected.

6. Now set the variable `n` to equal 10 and create the following vector

    ```
    y1 <- 1:n-1
    ```

    What did you get and why?
    Create a second vector

    ```
    y2 <- 1:(n-1)
    ```

    What is the difference?

    What we see here is an example of how operations are prioritized. `:` has higher priority than `-`. Higher prioritization will be executed first. This is good to be aware of. Try out another example:

    ```
    1+2*3 
    ```

    What do you think the result is? Which operation has the highest priority? How can you write this so that the result equals 9?

7. Before you move to the next exercise we encourage you to write some notes related to your code. That is, write some text either above ore below the code chunk, explaining what's in the chunk.


***
### Next: [Factors](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-IV:-Factors) 
### Previous: [Working with R Notebooks](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-II:-Working-with-R-Notebooks)  
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 