This is example tree used for testing functions. It is based on the tree after Bininda-Emonds et al. 2007. It has been taxonomically informed using the `searchTxnyms()` function and the NCBI taxonomic database (Federhen, 2012). [See the original code for formatting the tree](https://github.com/DomBennett/treeman/blob/master/other/generate_tree_data.R).

**Example code**

```r
library(treeman)
data(mammals)
summary(mammals)
mammals[['Homo_sapiens']]
?mammals
```


**Reference**

Bininda-Emonds et al. 2007. The Delayed Rise of Present-Day Mammals. _Nature_, 446(7135): 507-512

Federhen, 2012. The NCBI Taxonomy database. _Nucleic Acids Research_, 40(Database issue):D136-43. doi: 10.1093/nar/gkr1178.

**Next page: [Avian supertree](https://github.com/DomBennett/treeman/wiki/bird-tree)**