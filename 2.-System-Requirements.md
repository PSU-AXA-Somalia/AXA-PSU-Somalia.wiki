
## What do I need to run this?

### Space!

**WARNING - RUNNING OUTSIDE THE SAMPLE DATA HERE WILL TAKE SEVERAL Gb SPACE - CONSIDER RUNNING ON A HARD-DRIVE**


### Software requirements

To run, this needs AT LEAST:

 - R version 4.1.0 (2021-05-18) -- "Camp Pontanezen"
 - R-Studio version Version 1.4.1717 ("Juliet Rose")

To learn more if you are new to R, see here: https://psu-spatial.github.io/Geog364-2021/pg_Tut1_about.html

### Package versions

You also need NEWLY UPDATED (Nov 2021) versions of these packages and their dependencies: *doParallel, dplyr, exactextractr, foreach, leaflet, matlab, ncdf4, parallel, readr, remotes, sp, sf, stringr, tidyverse, tmap, usethis*

You also need this package to be installed from github:  https://github.com/hgreatrex/Greatrex.Functions

#### R code to do install these

If you have admin access on your computer, you can do this very fast by updating R/R-Studio, opening R studio and running these commands:

```{r}
 # Install packages from CRAN
 install.packages(c("sp","sf","ncdf4","exactextractr",
                             "tmap"," leaflet","matlab","remotes",
                             "parallel","foreach","doParallel", 
                            "dplyr","stringr", "readr","usethis"),dependencies=TRUE)

 # Then install this package from github:
 remotes::install_github('hgreatrex/Greatrex.Functions',force=TRUE)

```

If you don't have admin access, please work with someone who does to make this happen.

