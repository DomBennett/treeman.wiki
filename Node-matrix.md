Although the `TreeMan` object is based around a node list, it is also possible to create a node matrix. When generated a node matrix can provided substantial speed-ups for certain computational tasks, particularly look-up tasks. The node matrix, however, can take time to generate and takes up a lot of memory.

```r
library(treeman)
data(mammals)
# add a node matrix
mammals2 <- addNdmtrx(mammals)
# in the R environment both objects appear to have the same size
object.size(mammals)
object.size(mammals2)
# but upon bringing the node matrix into the environment
# we can see it occupies ~20 times more memory
ndmtrx <- mammals2@ndmtrx[1:mammals@nall,
                          1:mammals@nall]
```

**How the node matrix works**





