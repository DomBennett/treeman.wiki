Due to the list nature of the `TreeMan` object, a tree in `treeman` can be taxonomically informed. A special data slot, `txnyms`, can be added to a tree and its nodes. Unlike IDs, these taxonyms can be shared across multiple nodes. A user can download taxonomic information using the `searchTxnyms()` function or a user can provide their own information and add it to a tree using the `setTxnyms()` function. Taxonyms can be used to generate lineages with `getNdLng()`, find IDs referring to specific taxonyms with `getNdsFrmTxnyms()` or, through matching taxonomies, [add new tips to a tree with `pinTips()`](https://github.com/DomBennett/treeman/wiki/Pinning-tips).

**Add taxonyms**

```r
# Using searchTxnyms()
tree <- readTree(text='((((Homo_sapens,Pan_troglodytus),Gorilla_gorilla),Ailuropoda_melanoleuca),Gallus_gallus);')
txnyms <- searchTxnyms(tree)
```
```r
> print(txnyms)
           Homo_sapens        Pan_troglodytus                     n3        Gorilla_gorilla                     n5 
                "Homo"                  "Pan"            "Homininae"              "Gorilla"            "Homininae" 
Ailuropoda_melanoleuca                     n7          Gallus_gallus                     n9 
          "Ailuropoda"        "Boreoeutheria"               "Gallus"              "Amniota" 
```

`searchTxnyms()` uses the `taxaResolve()` function that relies on the [Global Names Resolver](http://resolver.globalnames.org/). This searches online taxonomic databases and can match names even if names are misspelt (e.g. _Homo sapens_). The `searchTxnyms()` function attempts to find the lowest level taxonomic names unique to all a node's descendants. It returns a vector of txnyms for each node. These can be added to the tree with `setTxnyms()`.

```r
tree <- setTxnyms(tree, txnyms)
```

A user could alternatively, define each of the node taxonyms manually or through a different resource. The `txnyms` vector need not represent all the nodes. Interrogating the lineages of a tree where not all the nodes have a taxonym may, however, cause issues.

To add taxonyms from a Newick file, a user can make use of the `spcl_slt_nm` argument in `readTree()`.

```r
# Example Newick tree, where the node labels are taxonomic lineage names
text <- "(genus1_species1:0.1,genus1_species2:0.2,(genus2_species3:0.3,genus2_species4:0.4)subfamily1:0.5)family1;"

#  Read in the tree, assigning the node labels to a special slotname 
tree <- readTree(text=text, spcl_slt_nm='taxonomic_info')
txnyms <- tree['taxonomic_info']

# Generate a `txnyms`-like list
best_guess_genus_names <- gsub(replacement = "", pattern = "_.*$", x = names(txnyms))
txnyms[is.na(txnyms)] <- best_guess_genus_names[is.na(txnyms)]
tree <- setTxnyms(tree, txnyms)

# Clean-up and check
tree <- rmOtherSlt(tree = tree, slt_nm = "taxonomic_info")
summary(tree)
```

**Using taxonyms**

With taxonyms added to a tree you can use them to identify nodes of interest or generate lineages.

```r
> getNdsFrmTxnyms(tree, 'Homininae')
$Homininae
[1] "n3" "n5"
> getNdLng(tree, 'Homo_sapens')
[1] "Amniota"       "Boreoeutheria" "Homininae"     "Homo"  
```

Larger taxonomically-informed trees are available for exploring.

```r
> data(mammals)
> getNdLng(mammals, 'Homo_sapiens')
 [1] "Mammalia"         "Theria"           "Eutheria"         "Boreoeutheria"    "Euarchontoglires"
 [6] "Primates"         "Haplorrhini"      "Simiiformes"      "Catarrhini"       "Hominoidea"      
[11] "Hominidae"        "Homininae"        "Homo"  
> data(birds)
> getNdLng(birds, 'Gallus_gallus')
[1] "Aves"        "Neognathae"  "Phasianidae" "Gallus" 
> data(plants)
> getNdLng(plants, 'Arabidopsis_thaliana')
[1] "Tracheophyta"  "Euphyllophyta" "Spermatophyta" ""              "Brassicales"   "Brassicaceae"  "Camelineae"   
[8] "Arabidopsis"  
```


**Next page: [Pinning tips](https://github.com/DomBennett/treeman/wiki/Pinning-tips)**