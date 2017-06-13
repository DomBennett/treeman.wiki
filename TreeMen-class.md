The `TreeMen` object is an S4 class for holding multiple `TreeMan` objects. It is returned if `readTree()` reads in multiple trees. It has the following slots:

* `treelist`    list of TreeMan objects
* `ntrees`      number of trees in object
* `ntips`       number of total number of tips

The `TreeMen` class can be invoked using either `cTrees()` or `as()`.

```R
t1 <- randTree(10)
t2 <- randTree(10)
# method 1
trees <- cTrees(t1, t2)
# method 2
trees <- as(list(t1, t2), 'TreeMen')
```

**Next page: [Get methods](https://github.com/DomBennett/treeman/wiki/get-methods)**