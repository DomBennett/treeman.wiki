To get trees into `treeman` you'll need to first save it in [Newick format](https://en.wikipedia.org/wiki/Newick_format) -- which is the most common text version of a tree. To read in a tree, use the `readTree()`.

```{R}
library(treeman)
tree <- readTree(file=[PATH_TO_TREE_FILE])
print(tree)
```

Additionally, you can read a tree using the Newick string like so.

```{R}
tree <- readTree(text="(A:0.1,B:0.2,(C:0.3,D:0.4):0.5);")
print(tree)
```

`treeman` allows trees to be unrooted/rooted, polytomous/bifurcating, with branch lengths/without branch lengths.

If converting between different R tree classes, I'd recommend converting it via a Newick string, or you can use `as()` with [MoreTreeTools](https://github.com/DomBennett/MoreTreeTools).

```{R}
library(MoreTreeTools)
tree <- treeman::readTree(text="(A:0.1,B:0.2,(C:0.3,D:0.4):0.5);")
# convert to phylo
tree <- as(tree, 'phylo')
# and back to TreeMan
tree <- as(tree, 'TreeMan')
```