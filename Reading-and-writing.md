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

`treeman` allows trees to be polytomous/bifurcating, with branch lengths/without branch lengths. Trees must be rooted. An unrooted tree is read in with a polytomous root node.

In the Newick format it is common for internal node labels to represent a range of different things (e.g. bootstrap values, taxonomic names). The node label values can be read into the `TreeMan` object and added to a user-defined slot. For example, the below Newick tree has bootstrap support values of 0.95 and 0.90 for the two internal nodes. These can be added to their own slot, `bootstrap`, with the `spcl_slt_nm` argument.

```r
text <- "(A:0.1,B:0.2,(C:0.3,D:0.4)0.95:0.5)0.90;"
tree <- readTree(text=text, spcl_slt_nm='bootstrap')
```
```r
> summary(tree)
Tree (TreeMan Object):
  + 4 tips
  + 2 internal nodes
  + Polytomous
  + PD 1.5
  + Root node is "n6"
  + With additional node slots:
    [bootstrap]
> tree['bootstrap']
     A      B      C      D     n5     n6 
    NA     NA     NA     NA "0.95" "0.90" 
```

A user can extract and manipulate data using the functions `setNdsSlt()`, `getNdsSlt()` and `rmOtherSlt()`.

```r
> getNdsSlt(tree, 'bootstrap', tree['nds'])
    n5     n6 
"0.95" "0.90" 
```

To encode more information in a tree file and for faster reading and writing see the page on the [`.trmn` format](https://github.com/DomBennett/treeman/wiki/trmn-format). For writing Newick tree files see the on [`ndLabels()`](https://github.com/DomBennett/treeman/wiki/Writing-in-Newick-with-ndLabels())


**Converting from APE**

The most common R package for phylogenetics is [ape](https://cran.r-project.org/web/packages/ape/index.html), any tree encoded in ape's `phylo` class can be converted to `TreeMan`.

```r
# convert to phylo
tree <- as(tree, 'phylo')
# and back to TreeMan
tree <- as(tree, 'TreeMan')
```

**Next page: [Getting](https://github.com/DomBennett/treeman/wiki/Getting)**