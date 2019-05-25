# Problems
* How to represent a graph as a data structure which 
     1. is efficiently traversable
     2. does not waste memory
     3. is nice/ellegant to work with
* Nodes shoule be able to contain "values**, how to we connect the abstract graph representations with those values?
* How do we save edges, and their correspoding information like labels and stuff.

# Details
We have to consider three different kinds of graph representations. Actually there are more to consider but I want to focuse on those three.

## Adjacency list
We can represent a graph as an adjacency list. 
**Pros**
 *Most memory efficient of those three*
 *"makes sense" and is generally easy to work with**
 
**Cons**
 *No way to save information in the abstract structure*
```
[
  [0,1,2,3],
  [0],
  [0],
  [0],
]
```
### Problem 
With this representation we have to watch out in the edge generation step because if we generate an edge for every pair of nodes in the list
we end up with to edges per adjacent pair of nodes which is wasting memory and speed for a lot of the algorithms because we traverse "the same" edge twice.

### Optimization
Also we can save space for undirected graphs because if $$j \in Adj[i] \land j > i \implies i \in Adj[j]$$ for i,j indices of existing nodes.
This means that we dont have to save the nodes for which this implication is true because we can infer their existence.

**Question** Is it worth it to save this space or should we add a method which converts the adj. list to the "not cyclic" version.
* Should we internally support all three representations or focus on one and convert when necessay, and if we use all three can we design the interface in way
which hides all ugliness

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
### Problem 
With this representation we have to watch out in the edge generation step because if we generate an edge for every pair of nodes in the list
we end up with to edges per adjacent pair of nodes which is wasting memory and speed for a lot of the algorithms because we traverse "the same" edge twice.

### Optimization
There is one problem with this representation, at least for undirected graphs, the adj. matrix is symmetrical which
means that it's unnecessary to save the whole matrix instead only the elements above the main diagonal could be saved.

**Question** Is it worth it to save this space or should we add a method which converts the adj. list to the "not cyclic" version.
* Should we internally support all three representations or focus on one and convert when necessay, and if we use all three can we design the interface in way
which hides all ugliness
## "Dict"-Representation
