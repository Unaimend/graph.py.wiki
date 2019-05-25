# Problem
How to represent a graph as a data structure 

# Details
We have to consider three different kinds of graph representations 

## Adjacency list\

We can represent a graph as an adjacency list.
```
[
  [0,1,2,3],
  [0],
  [0],
  [0],
]
```

With this representation we have to watch out in the edge generation step because if we generate an edge for every pair of nodes in the list
we end up with to edges per adjacent pair of nodes which is wasting memory and speed for a lot of the algorithms beaucse we traverse "the same" edge twice.


Also we can save space for undirected graphs because if $$j \in Adj[i] \land j > i \implies i \in Adj[j]$$ for i,j indices of existing nodes.
which means that we dont have to save the nodes for which this implication is true.
## Adjacency matrix

We can represent a graph a an adjenceny matrix.
```
[
  [1,1,1,1],
  [1,0,0,0],
  [1,0,0,0],
  [1,0,0,0],
]
```

### Optimization
There is one problem with this representation, at least for undirected graphs, the adj. matrix is symmetrical which
means that it's unnecessary to save the whole matrix instead only the elements above the main diagonal could be saved.
## "Dict"-Representation
