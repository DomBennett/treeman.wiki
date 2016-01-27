The `TreeMan` object comprises a list containing all the nodes in a tree. It also has additional key statistics or data slots that can be accessed using `[]` and the character string of whatever you want: tips, nodes, phylogenetic diversity etc. To get an idea of how this works, we can generate a small tree using the `randTree()` function.

```{R}
library(treeman)
# Generate random tree
tree <- randTree(10)
# Print to get basic stats
print(tree)
```

To get an idea of what we're handling we can take a peak at the tree using the `viz()` method which will plot a crude representation of the tree with all nodes indicated.

```{R}
viz(tree)
```

Now we have a tree, we can then use it to access any information we want.

```{R}
tree['tips']  # return all tips IDs
tree['nodes']  # return all internal node IDs
tree['all']  # return boths tips and nodes
tree['ntips']  # count all tips
tree['nnodes']  # count all internal nodes
tree['root']  # identify root node
tree['pd']  # return phylogenetic diversity
tree['age']  # return age of tree
tree['ultr']  # is ultrametric?
tree['ply']  # is polytomous?
tree['ext']  # return all extant tip IDs
tree['exc']  # return all extinct tip IDs
```

We can also use it to investigate nodes inidividually using the `[[]]`. To do this, however, we need to know the ID of the node we're interested in.

```{R}
node <- tree[['n2']]
print(node)
```

The returned `Node` also has a similar functionality to the tree; we can access information again using `[]`.

```{R}
node['age']  # .... nchildren, pd, etc.
```

If you ever forget what information an object contains, remember you can always use `str()` to find out.

```{R}
str(tree)
str(node)
```