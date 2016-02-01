```{R}
# Libraries
library(treeman)
library(doMC)
library(foreach)
# find out how many cores you have
n <- detectCores()
# set-up
registerDoMC(cores=n)
# load large tree
load("mammals")
# run w/o parallelisation
lineages <- getNodesLineage(tree, ids=tree["tips"])
# run w/ parallelisation
lineages <- getNodesLineage(tree, ids=tree["tips"], .parallel=TRUE)
```