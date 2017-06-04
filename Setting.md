For changing tree parameters there are a set of methods called `set` methods. These are used to update the tip IDs, remove spans, etc.

Change tree age.
```{R}
tree <- randTree(10)
(getAge(tree))
# recalibrate the tree's age
tree <- setAge(tree, val=1)
(getAge(tree))
```

See [set-methods](https://github.com/DomBennett/treeman/wiki/set-methods) for a full list.

**Next page: (Manipulating)[https://github.com/DomBennett/treeman/wiki/Manipulating]**