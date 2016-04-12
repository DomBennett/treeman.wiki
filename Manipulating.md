Adding or removing tips in the tree, be it inidvidually or as a set process, is termed manipulating the tree and is implemented using the `manipulation` methods. A basic example where you might need these sorts of methods is if you need to add a tip to an already exisitng phylogenetic tree. Say, you have a tree of all the gibbons but there is one gibbon species that isn't in the tree, *Hylobates siki*. Molecular work suggests it's most closely related species is *Hylobates leucogenys* from which it separated 0.46 MYA. Well, you can add it like so....

```{R}
# get the mammal supertree
data(mammals)
# get just gibbons
gibbon_ids <- getTxnyms(mammals, 'Hylobates')
# n818 is the parent of all gibbons
gibbons <- getSubtree(mammals, id='n818')
# add new tip
id <- 'Hylobates_siki'
sister <- 'Hylobates_leucogenys'
end <- 0  # H. siki exists in the present
start <- 0.46  # H. siki appeared 0.46 MYA
gibbons <- addTip(gibbons, id=id, sister=sister, end=end, start=start)
print(gibbons[['Hylobates_siki']])
```

For a full list of current manipulation methods see the [manip-methods page](https://github.com/DomBennett/treeman/wiki/manip-methods).