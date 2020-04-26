## R Packages

In these exercises we will work with a number of different packages.

1.  For power analysis we need the package `pwr`, install this package
    from CRAN using the `install.packages()` function. Remember that you
    need to use " " around the package name.
2.  Another package is the `multtest` package, this package was
    previously on CRAN, but now only available from Bioconductor, so to
    install the package type

<!-- end list -->

``` r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("multtest")
```

***
### Next: [Randomization](https://github.com/bcfgothenburg/VT20/wiki/ExpDesign-I:-Randomization)
### Home: [R programming](https://github.com/bcfgothenburg/VT20/wiki/R-programming)