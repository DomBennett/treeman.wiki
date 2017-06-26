**Understanding the Newick format**

The Newick tree format is a common text based file format for encoding a phylogenetic tree. Unlike, `.trmn` it can only hold additional information (other than spans) for the internal nodes. For example the below tree contains branch lengths, tip labels and, for internal nodes, bootstrap support values.

```
(((A:1.0,B:1.0)0.95:1.0,(C:1.0,D:1.0)0.90:1.0)0.95:1.0,E:1.0)1.00:1.00;
```

All its branch lengths are 1.0, its tips are labelled A, B, C, D and E. Internal nodes occur at every `)`. The bootstrap support values are indicated at these points before the `:` -- which itself indicates the branch length. The support values are thus as follows (from left-right): 0.95, 0.90, 0.95 and 1.00. 