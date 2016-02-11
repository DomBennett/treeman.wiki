In this case example, we have a large molecular phylogeny but they're many tips we know of that are missing. To rectify this, we can randomly pin new tips to the tree, constraining where these missing tips are added by lineages determined using an online taxonomic database. To do this we can use the treeman function `pinTips()`.

The script for doing this can be found [here](https://github.com/DomBennett/treeman/blob/master/other/1_pinning.R). The script requires [`treemantools`](https://github.com/DomBennett/treemantools) to be installed.

