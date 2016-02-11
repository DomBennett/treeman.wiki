A `TreeMan` object is made up a series of `Node` objects that are held in a `nodelist`. A `Node` can be extracted from a tree using `[[]]`. Printing a node to console will display key statistics. This can make navigating a tree easy.

```{R}
data(mammals)
print(mammals[['Homo_sapiens']])
```

Statistics can be extracted from a node using `[]`.

```{R}
node <- mammals[['Homo_sapiens']]
node['span']
```

Currently there are no methods associated with the `Node` class.