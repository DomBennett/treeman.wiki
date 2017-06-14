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

In `.trmn` format we can encode this tree by identifying all the pre-nodes of every node. By convention, the root node always points to itself. The pre-node or `prinds` column of the format is defined as an ordered vector of integers for each node. The first node points at the first, the second at the first, the third at the first.... etc.

```
-------------------------------
| 1st | 2nd | 3rd | 4th | 5th |
-------------------------------
|  1  |  1  |  1  |  2  |  2  |
-------------------------------
```

Additional information about each node can then be added in a `csv` format. For example, we can tip and node labels, branch/span lengths and more.

```
          +--1--+ 'A'
          |
     +-1--+ 'AB'
     |    |
     |    +--1--+ 'B
--1--+ 'root'
     |
     +-----2----+ 'C'
```
```
prind,id,spn
1,root,1
1,AB,1
1,C,2
2,A,1
2,B,1
```

**Tree of Apes**

Reading and writing in `.trmn` is performed with the `readTrmn()` and `writeTrmn()` functions. These functions can read and write multiple trees into a single file. Each tree in the file is determined with the column `tree`. The `.trmn` format must have three of the following columns: `tree`, `print` and `id`. Any file without these will fail to load. To give a real-world example, here is the tree of apes.

![apes](https://raw.githubusercontent.com/DomBennett/treeman/master/other/apes.png)

In addition to the tree structure, taxonyms are stored in the corresponding `.trmn` file.

```
tree,prind,id,spn,txnym
1,1,n2961,0,Hominoidea
1,8,Gorilla_gorilla,12.7,Gorilla
1,7,Homo_sapiens,9.7,Homo
1,6,Pan_paniscus,3.9,Pan
1,6,Pan_troglodytes,3.9,Pan
1,7,n2938,5.8,Pan
1,8,n2939,3,Homininae
1,10,n2940,7,Homininae
1,10,Pongo_pygmaeus,19.7,Pongo
1,1,n2942,3.8,Hominidae
1,16,Hylobates_agilis,4.5,Hylobates
1,16,Hylobates_lar,4.5,Hylobates
1,16,Hylobates_moloch,4.5,Hylobates
1,16,Hylobates_muelleri,4.5,Hylobates
1,16,Hylobates_pileatus,4.5,Hylobates
1,18,n2948,0.2,Hylobates
1,18,Hylobates_klossii,4.7,Hylobates
1,20,n2950,3.9,Hylobates
1,20,Hylobates_hoolock,8.6,Hylobates
1,22,n2952,0.2,Hylobates
1,22,Hylobates_syndactylus,8.8,Hylobates
1,28,n2954,0.6,Hylobates
1,25,Hylobates_concolor,2.8,Hylobates
1,25,Hylobates_leucogenys,2.8,Hylobates
1,27,n2957,4.6,Hylobates
1,27,Hylobates_gabriellae,7.4,Hylobates
1,28,n2959,2,Hylobates
1,1,n2960,14.1,Hylobates
```


**Next page: [Mammalian supertree](https://github.com/DomBennett/treeman/wiki/mammal-tree)**