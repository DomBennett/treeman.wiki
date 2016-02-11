Any statitics that can be calculated from a tree is performed using `treeman`'s `calc` methods. These methods are all prefixed with calc_ and can often be parallelized. Example calc methods include calculating the distances between trees, calculating the distance matrix between nodes and tips, calculating evolutionary distinctness.

```{R}
# two random trees
t1 <- randTree(100)
t2 <- randTree(100)
# calculate robinson-foulds distance
rf_dst <- calcDstRF(t1, t2, nrmlsd=FALSE)
# calculate branch length distance
bld_dst <- calcDstBLD(t1, t2, nrmlsd=FALSE)
```

For a full list of `calc-methods` see this [page](https://github.com/DomBennett/treeman/wiki/calc-methods) 