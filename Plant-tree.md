This is example tree used for testing functions. It is based on the tree of all European flora Durka and Michalski 2012. It has been taxonomically informed using the `searchTxnyms()` function and the NCBI taxonomic database (Federhen, 2012). [See the original code for formatting the tree](https://github.com/DomBennett/treeman/blob/master/other/generate_tree_data.R).

**Example code**

```r
library(treeman)
data(plants)
summary(plants)
plants[['Arabidopsis_thaliana']]
?plants
```

**Reference**

Durka, W. and Michalski, S.G. 2012. Daphne: a dated phylogeny of a large European flora for phylogenetically informed ecological analyses. _Ecology_ 93:2297–2297.

Federhen, 2012. The NCBI Taxonomy database. _Nucleic Acids Research_, 40(Database issue):D136-43. doi: 10.1093/nar/gkr1178.

**Next page: [Node class](https://github.com/DomBennett/treeman/wiki/Node-class)**