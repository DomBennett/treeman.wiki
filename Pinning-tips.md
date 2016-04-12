**Aim**: Add missing tips to a phylogeny

**Ingredients**

* Vector of missing names
* List of taxonomic lineages for each name
* Tree with taxonomic label for every node

**Problem**

In this case example, we have a large molecular phylogeny (all the mammals) but they're many tips we know of that are missing. To rectify this, we can randomly pin new tips to the tree, constraining where these missing tips are added by lineages determined using an online taxonomic database. To do this we can use the treeman function `pinTips()`.

The first step is to take our missing names (which in this case is all names listed in NCBI but not in the mammalian super tree) and resolve them using online taxonomies in order to get the lineages for each name. For the purposes of this example, this has already been performed, using [MoreTreeTools'](https://github.com/DomBennett/MoreTreeTools) `taxaResolve()`, and the results can be downloaded online, as shown in the script below. 

**Steps and code**

Load the library and retrieve the tree and taxonomically resolved missing names.

```R
library(treeman)
data(mammals)  # loads for mammlian supertree, 'mammals'
load(url("https://github.com/DomBennett/treeman/raw/master/other/1_pinning.RData"))  # loads resolved names, 'rslvd_mammals'
```

Select 100 names at random; convert the lineages into a list; add _ where there are spaces to avoid naming issues; and create a vector of 0s because all the new tips will end in the present (extinct tips will have postive values).

```R
rnds <- sample(1:nrow(rslvd_mammals), 100)
rslvd_mammals <- rslvd_mammals[rnds, ]
lngs <- mlply(rslvd_mammals, function(lineage, ...) strsplit(lineage, '\\|')[[1]])
tids <- gsub("\\s+", "_", rslvd_mammals$search_name)  # always replace spaces with _
ends <- rep(0, length(tids))  # all tips end in the present
```

Use `pinTips()`!

```R
pinned_tree <- pinTips(tree=mammals, lngs=lngs, tids=tids, ends=ends)
p_added <- sum(tids %in% pinned_tree['tips'])
cat('[', p_added, '%] of n pinned to mammals', sep='')
```

For the full working script that also plots the resulting tree with MoreTreeTools, click [here](https://github.com/DomBennett/treeman/blob/master/other/1_pinning.R).

