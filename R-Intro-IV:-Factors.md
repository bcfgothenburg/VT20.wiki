1. Insert a new R code chunk where you create two vectors, `measure` and `type`, of length 10 using the following code

    ```
    measure <- sample(1:3, 10, replace=T)
    type <- sample(c("a", "b", "c"), 10, replace=T)
    ```

2. Translate `type` into a factor using the function `as.factor()`.

3. Print out `type` to see how it looks.

4. Now print the expression `c(type,"d")`. 

   You will notice that "a", "b" and "c" in `type` suddenly changed to numbers. Factors are troublesome in many ways and you need to be careful when you work with them, but when we can use them as categories in statistical analysis they are really useful. We will work more with that in the statistics part of the course but here is a short example. Copy and run the code:

    ```
    tapply(measure, type, mean)
    ```

    This is a very quick and easy way to calculate the mean of `measure` within each factor in `type`. To place it in a real context, you can imagine that `type` was some sample type and `measure` was some measure performed on the samples.


***
### Next: [Data frames](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-V:-Data-frames) 
### Previous: [Vectors](https://github.com/bcfgothenburg/VT20/wiki/R-Intro-III:-Vectors)  
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming) 