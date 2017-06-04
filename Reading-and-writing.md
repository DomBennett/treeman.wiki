**Newick**

To get trees into `treeman` you'll need to first save it in [Newick format](https://en.wikipedia.org/wiki/Newick_format) -- which is the most common text version of a tree. To read in a tree, use the `readTree()`.

```r
library(treeman)
tree <- readTree(file=[PATH_TO_TREE_FILE])
summary(tree)
```

Additionally, you can read a tree using the Newick string like so.

```r
tree <- readTree(text="(A:0.1,B:0.2,(C:0.3,D:0.4):0.5);")
summary(tree)
```

`treeman` allows trees to be polytomous/bifurcating, with branch lengths/without branch lengths. Trees must be rooted.


**Converting from APE**

The most common R package for phylogenetics is [ape](https://cran.r-project.org/web/packages/ape/index.html), any tree encoded in ape's `phylo` class can be converted to `TreeMan`.

```r
# convert to phylo
tree <- as(tree, 'phylo')
# and back to TreeMan
tree <- as(tree, 'TreeMan')
```

**Next page: [Getting](https://github.com/DomBennett/treeman/wiki/Getting)**