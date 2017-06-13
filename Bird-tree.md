This is example tree used for testing functions. It is based on the tree after [Jetz et al. 2012](http://birdtree.org/). It has been taxonomically informed using the `searchTxnyms()` function and the NCBI taxonomic database (Federhen, 2012). [See the original code for formatting the tree](https://github.com/DomBennett/treeman/blob/master/other/generate_tree_data.R).

**Example code**

```r
library(treeman)
data(birds)
summary(birds)
birds[['Gallus_gallus']]
?birds
```


**Reference**

Jetz, W., Thomas, G.H., Joy, J.B., Hartmann, K. and Mooers, A.O. 2012. The global diversity of birds in space and time. _Nature_, 491: 444-448

Federhen, 2012. The NCBI Taxonomy database. _Nucleic Acids Research_, 40(Database issue):D136-43. doi: 10.1093/nar/gkr1178.

**Next page: [Plant super tree](https://github.com/DomBennett/treeman/wiki/plant-tree)**