**Understanding the Newick format**

The Newick tree format is a common text based file format for encoding a phylogenetic tree. The file format can be recognised with the `.tre` ending. Opening a `.tre` file in a text editor will reveal the 'tree string', a series of `(),;` that indicate nodes in a tree. Unlike, `.trmn` it can only hold additional information (other than spans) for the internal nodes. For example the below tree string contains branch lengths, tip labels and, for internal nodes, bootstrap support values.

```
(((A:1.0,B:1.0)0.95:1.0,(C:1.0,D:1.0)0.90:1.0)0.95:1.0,E:1.0)1.00:1.0;
```

All its branch lengths are 1.0, its tips are labelled A, B, C, D and E. Internal nodes occur at every `)`. The bootstrap support values are indicated at these points before the `:` -- which itself indicates the branch length. The support values are thus as follows (from left-right): 0.95, 0.90, 0.95 and 1.00.

Because there is a range of information that can be contained with a `TreeMan` object, the `writeTree()` has a special way for handling what information to store at these points in the tree string, the `ndLabels()` function.

**ndLabels()**

The `ndLabels()` function is an argument that can be passed to the `writeTree()` function to control what is printed into the tree string for the internal nodes. If the above tree were read with `readTree()` and then written out again as a file with `writeTree()` the resulting tree string would be missing the bootstrap supports.

```
(((A:1.0,B:1.0):1.0,(C:1.0,D:1.0):1.0):1.0,E:1.0):1.0;
```

This is because by default the `nodeLabels()` be default returns `NULL`.

```r
nodeLabels <- function(nd) {
   NULL
}
```

To make it return the bootstrap support values, the `nodeLabels()` would instead need to be defined as so.

```r
nodeLabels <- function(nd) {
   nd[['bootstrap']]
}
```

The `nd` argument that is passed to the `ndLabels()` function is a list object containing all the information for a node. To get an idea of what is contained within a node list, extract a node directly from the `ndlst`.

```R
tree <- readTree(text='(((A:1.0,B:1.0)0.95:1.0,(C:1.0,D:1.0)0.90:1.0)0.95:1.0,E:1.0)1.00:1.0;',
    spcl_slt_nm='bootstrap')
# let's look at the root in ndlst
rid <- tree@root
nd <- tree@ndlst[[rid]]
```
```R
> print(nd)
$id
[1] "n9"

$ptid
[1] "n7" "E" 

$prid
[1] "n9"

$spn
[1] 1

$bootstrap
[1] "1.00"
```

As we can see upon printing the node information directly from the `ndlst`, bootstrap is an available named entry and can be accessed with `nd[['bootstrap']]`.

In the above example, I show how bootstrap information contained already within the nodes' trees can be added to the Newick tree string. The `ndLabels()` function, however, allows a user to define whatever they may like to be placed as internal node labels. For example, the user could insert information contained from elsewhere. E.g. a from a vector of external taxonyms.

```R
# txnyms
txnyms <- c('F', 'G', 'H', 'I')
names(txnyms) <- tree@nds
# ndLabels
ndLabels <- function(nd) {
    id <- nd[['id']]  # all nodes have ids
    # use the id to extract the correct taxonym
    return(txnyms[[id]])
}
writeTree(tree, file='example.tre', ndLabels=ndLabels)
```

The above results in the following tree string being written.

```
(((A:1,B:1)F:1,(C:1,D:1)G:1)H:1,E:1)I:1;
```


**Next page: [.trmn file format](https://github.com/DomBennett/treeman/wiki/trmn-format)**