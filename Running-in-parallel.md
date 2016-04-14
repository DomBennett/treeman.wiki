`treeman` makes use of [`plyr`](http://plyr.had.co.nz/) vectorization whenever it can. One advantage of `plyr` is how readily loops can be parallelized. For certain functions in the `treeman` package the `.parallel` argument can be set to `TRUE`, speeding up the execution of the code. To do this, the R environment must first be set-up for running in parallel. This requires different additional packages between UNIX systems and Windows. The example below should work on a Mac or Linux machine:

```{R}
# Libraries
library(treeman)
library(doMC)
# find out how many cores you have
n <- detectCores()
# set-up
registerDoMC(cores=n)
# load large tree
data("mammals")
# run w/o parallelisation
lineages <- getNdsLineage(mammals, ids=mammals["tips"])
# run w/ parallelisation
lineages <- getNdsLineage(mammals, ids=mammals["tips"], .parallel=TRUE)
```

And this should work for Windows:

```{R}
# Libraries
library(treeman)
library(doSNOW)
registerDoSNOW(makeCluster(2, type="SOCK"))
# load large tree
data("mammals")
# run w/o parallelisation
lineages <- getNdsLineage(mammals, ids=mammals["tips"])
# run w/ parallelisation
lineages <- getNdsLineage(mammals, ids=mammals["tips"], .parallel=TRUE)
```