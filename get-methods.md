### get_Slot

```{R}
getNodeSlot(tree, name, id)
getNodesSlot(tree, name, ids)
```

Extract node data slot from a node in the tree. `getNodeSlot()` is faster than `tree[[id]][slot_name]`. `getNodesSlot()` works across all named slots in a tree's nodes, returns either vector or list. For example, it can be used to get all the spans of a tree into a list.

```{R}
library(treeman)
tree <- randTree(10)
# get all spans of a tree
spns <- getNodesSlot(tree, name="span", ids=tree["all"])
```

### get_Children

### get_Age

### get_Prid

### get_Ptid

### get_Lineage

### getSubtree

### getParent

### getPath