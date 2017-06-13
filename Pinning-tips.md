**Aim**: Add missing tips to a phylogeny

**Ingredients**

* Vector of missing names
* List of taxonomic lineages for each name
* Tree with taxonomic label for every node

**Problem**

In this case example, we have a large molecular phylogeny (all the mammals) but they're many tips we know of that are missing. To rectify this, we can randomly pin new tips to the tree, constraining where these missing tips are added by lineages determined using an online taxonomic database. To do this we can use the treeman function `pinTips()`.

The first step is to take our missing names (which in this case is all names listed in NCBI but not in the mammalian super tree) and resolve them using online taxonomies in order to get the lineages for each name. For the purposes of this example, this has already been performed, using `taxaResolve()`, and the results can be downloaded online, as shown in the script below.

**Steps and code**

Load the library and retrieve the tree and taxonomically resolved missing names.

```R
library(treeman)
data(mammals)  # loads for mammlian supertree, 'mammals'
load(url("https://github.com/DomBennett/treeman/raw/master/other/1_pinning.RData"))
```

Select 100 names at random; convert the lineages into a list; make sure there are no names that do not have mammalia in their lineage; add _ where there are spaces to avoid naming issues; and create a vector of 0s because all the new tips will end in the present (extinct tips would have postive values).

```r
n <- 100
rnds <- sample(1:nrow(rslvd_mammals), n)
rslvd_mammals <- rslvd_mammals[rnds, ]
lngs <- lapply(rslvd_mammals$lineage, function(lineage, ...) strsplit(lineage, '\\|')[[1]])
# remove everything before mammalia
pull <- sapply(lngs, function(lineage) any(grepl('mammalia', lineage, ignore.case=TRUE)))
lngs <- lngs[pull]
lngs <- lapply(lngs, function(lineage) {
  lineage[-1*(1:(which(grepl('mammalia', lineage, ignore.case=TRUE)) - 1))]
  })
# always replace spaces with _
lngs <- lapply(lngs, function(x) gsub("\\s+", "_", x))
tids <- gsub("\\s+", "_", rslvd_mammals$search_name)
tids <- tids[pull]
ends <- rep(0, length(tids))  # all tips end in the present
```

Use `pinTips()`!

```R
pinned_tree <- pinTips(tree=mammals, lngs=lngs, tids=tids,
                       end_ages=ends, tree_age=tree_age)
pinned_tree <- updateSlts(pinned_tree)
```

![Pinned tree](https://raw.githubusercontent.com/DomBennett/treeman/master/other/pinning.png)

For the full working script that also plots the resulting tree with APE, click [here](https://github.com/DomBennett/treeman/blob/master/other/1_pinning.R).

**Next page: [Simulating tree growth](https://github.com/DomBennett/treeman/wiki/Simulating)**

