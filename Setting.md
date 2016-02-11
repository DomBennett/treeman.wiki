For changing tree parameters there are a set of methods called `set` methods. These are used to update the tip IDs, remove spans, change the root etc.

```{R}
tree <- randTree(10)
print(tree['age']
# recalibrate the tree's age
tree <- setAge(tree, val=1)
print(tree['age']
```

See [set-methods](https://github.com/DomBennett/treeman/wiki/set-methods) for a full list. 