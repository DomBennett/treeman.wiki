# treeman

> An R package for manipulating phylogentic trees using an efficient and intuitive S4 class

**_Version 1.1 soon to be released!_**

**Installation**

Version 1.0 is currently available on CRAN. Version 1.1 is soon to be uploaded to CRAN but can be installed from GitHub using the `devtools` library.

```{R}
# install development copy
library(devtools)
install_github('dombennett/treeman')
```

**Terminology and structure**

![tree-labels](https://raw.githubusercontent.com/DomBennett/treeman/master/other/tree-labels.jpg)

The `treeman` package contains a `TreeMan` class that encodes a phylogenetic tree as a list of nodes, each with a unique ID. The above diagram indicates how a tree (A), is composed of nodes (B) and is summarised in the `TreeMan` object (C). Key terms that `treeman` uses are *span* to refer to the length of the preceding branch of a node, *pre-node ID* or *prid* to refer to the parent node's ID and *post-node ID* or *ptid* to refer to the directly descending node IDs. 

**Efficient and intuitive**

![compare](https://raw.githubusercontent.com/DomBennett/treeman/master/other/compare.jpeg)

Manipulating trees with `treeman` is designed to be as intuitive as possible in R. Generally it's faster with the `TreeMan` class than with others, such as the more common `phylo` class because adding a new tip or removing is computationally similar to adding or removing an element in a list. Above, shows the amount of time it takes to add 10 new tips to a tree of different sizes -- generated with this [script](https://github.com/DomBennett/treeman/blob/master/other/compare.R)

To get to know the `TreeMan` class check out the quick guides, in particular the guide on [key stats](https://github.com/DomBennett/treeman/wiki/Tree-stats). For example cases of how all of the methods in `treeman` can be combined for analyses see the example cases. And for up-to-date descriptions of all the methods see the get, set, manip and calc pages.