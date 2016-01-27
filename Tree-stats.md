```{R}
library(treeman)
# Generate random tree
tree <- randTree(10)
# Print to get basic stats
print(tree)
# Currently available methods
tree['tips']  # return all tips IDs
tree['nodes']  # return all internal node IDs
tree['ntips']  # count all tips
tree['nnodes']  # count all internal nodes
tree['root']  # identify root node
tree[['t1']]  # return t1 node object
tree['pd']  # return phylogenetic diversity
tree['age']  # return age of tree
tree['ultr']  # is ultrametric?
tree['ply']  # is polytomous?
tree['ext']  # return all extant tip IDs
tree['exc']  # return all extinct tip IDs
# Because all nodes are lists with metadata we can readily
#  get specific information on nodes of interest
node <- tree[['n2']]
print(node)
# And then use the same syntax for the tree
node['age']  # .... nchildren, pd, etc.
```