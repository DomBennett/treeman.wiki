Trees are most commonly saved in a file format called [Newick](https://en.wikipedia.org/wiki/Newick_format). This format describes trees using `()` and `,`. While intuitive, reading such a tree computationally can be difficult as it requires character parsing, additionally the format can only hold a limited amount of information about the tree. The `treeman` package comes with its own file format that is more compatible with a the `TreeMan` object. This format is called `.trmn` and is a essentially comma-separated file with one column dedicated to pre-node information.

**Introducing the format**

Let's imagine a simple tree of 5 nodes and 3 tips.

```
          +-----+ 5
          |
     +----+ 2
     |    |
     |    +-----+ 4
-----+ 1
     |
     +----------+ 3
```

In `.trmn` format we can encode this tree by identifying all the pre-nodes of every node. By convention, the root node always points to itself. The pre-node or `prinds` column of the format is then just a integer vector of positions in the in vector.

```
-------------------------------
| 1st | 2nd | 3rd | 4th | 5th |
-------------------------------
|  1  |  1  |  1  |  2  |  2  |
-------------------------------
```


**Next page: [Mammalian supertree](https://github.com/DomBennett/treeman/wiki/mammal-tree)**