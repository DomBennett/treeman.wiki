? Note. The `ndlst` has changed since version 1 

**Seeing the `ndlst`**

The `ndlst` is the central feature of a tree in `treeman`. It is simple a list of nodes, each node of which is also a list. The `ndlst` can be extracted using R's S4 class `@` symbol.

```R
> tree <- randTree(10)
> print(tree@ndlst[['n1']])
$id
[1] "n1"

$ptid
[1] "n2" "n5"

$prid
[1] "n1"

$spn
[1] 0
```

The `treeman` package is designed for a user to manipulate the `ndlst` without the need to access it directly as above. If, however, a user wishes to develop their own code (e.g. new get, set or manip functions), it may be necessary to manipulate the `ndlst` directly.

**Rules of the `ndlst`**

At a minimum requirement, a node in the `ndlst` must always have the following named elements: `id`, `ptid`, `prid` and `spn`. For a tree without branch lengths, the spn in all nodes is 0. Tip nodes can be identified as nodes where `length(nd[['ptid') == 0`. Root nodes can be identifed by `nd[['id']] == nd[['prid']]`. In addition, a node in the `ndlst` can contained any extra named slots of any format. These are termed the user defined slots and can be manipulated with `setNdSlt` and `setNdsSlt` provided their name is added to the `othr_slt_nms` of the `TreeMan` object.

If a user is manipulating a tree's `ndlst` directly, it is advisable to always ensure your changes have not corrupted the tree's structure. To do this, you can test your `ndlst` with `checkNdlst()`. For example, let's take a tree and set one of the internal node's prids as one of its ptids.

```R
tree <- randTree(10)
tree@ndlst[['n2']][['prid']] <- tree@ndlst[['n2']][['ptid']][[1]]
```

Running `checkNdlst()` will reveal where there may be an error.
```R
> checkNdlst(ndlst=tree@ndlst, root=tree@root)
These nodes are invalid:
n2
 
[1] FALSE
```

Remember a tree in `treeman` cannot have circularity, IDs must all be unique and IDs must contain only alphanumeric characters and _.

In addition, after any manipulation a tree should have its slots updated, and if there has been any changes in node structure, the function `pstMnp()` should be run. This function updates the `prinds` and `tinds` of a tree. `prinds` is an index of pre-nodes for all the nodes, it is the same as the `prid` in the `.trmn` file format. `tinds` is a vector of indexes for all tips in the tree. These slots are important for `ndmtrx` functionality and checking tree structure

In addition, to the `checkNdlst()` function, there is also the `fastCheckTreeMan()` function. This simply determines whether the `prinds` vector is not corrupted. For example, if any of the values in `prinds` is greater than its index value, the tree must be incorrect. In this way, `prinds` allows for faster tree checking and it can reveal errors which `checkNdlst()` can miss.

```R
tree <- randTree(10)
# set a tip as a prid
tree@ndlst[['n2']][['prid']] <- 't1'
tree <- pstMnp(tree)
checkNdlst(ndlst=tree@ndlst, root=tree@root)  # TRUE
fastCheckTreeMan(tree)  # FALSE
# bcs. fast check can test for circularity across the whole tree
# check the tree@prinds, one of the values will be greater than its index
```

**Next page: [Mammalian supertree](https://github.com/DomBennett/treeman/wiki/mammal-tree)**