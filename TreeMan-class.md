'TreeMan' is an S4 class that consists of the following slots:

* `nodelist`    list of nodes
* `tips`        vector of tip IDs (tids)
* `ntips`       number of tids
* `nodes`       vector  of node IDs (nids)
* `nnodes`      number of nids
* `all`         vector of nids and tids
* `nall`        number of nids and tids
* `root`        vector of root ID(s) (rid)
* `age`         number, max root to tip distance
* `pd`          number, total span
* `ext`         vector of extant tids
* `exc`         vector of extinct tids
* `wspn`        logical, with spans or not
* `ultr`        logical, ultrametric or not
* `ply`         logical, polytomous or not
* `tol`         number, tolernace for determing exc

All slots are automatically updated whenever a `set` or `manip` method is used. It is not recommended that you ever print the `nodelist` to console (it can be very big). These slots can be accessed using `[]` or for development purposes using `@` will be marginally faster.

Multiple `TreeMan` objects should be stored in a [`TreeMen` object](https://github.com/DomBennett/treeman/wiki/TreeMen-class).