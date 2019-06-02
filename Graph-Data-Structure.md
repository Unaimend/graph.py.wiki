# Problem 1
* How to represent a graph as a data structure which 
     1. is efficiently traversable
     2. does not waste memory
     3. is nice/ellegant to work with
* Should we internally support all three representations or focus on one and convert when necessay?
## Details
We have to consider three different kinds of graph representations. Actually there are more to consider but I want to focuse on those three.

## Adjacency list
We can represent a graph as an adjacency list. 

**Pros**
 * Most memory efficient of those three
 * "makes sense" and is generally easy to work with
 
**Cons**
 * No way to save information in the abstract structure
 * If we use the index as an id the id's must be successive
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
we end up with to edges per adjacent pair of nodes which is wasting memory and speed for a lot of the algorithms because we traverse "the same** edge twice.


## Adjacency matrix

We can represent a graph a an adjenceny matrix.

**Cons**
 * Memory inefficient(requies N^2 space for a graph with n vertices)
 * No way to save information in the abstract structure
 * If we use the index as an id the id's must be successive
 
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


## "Dict"-Representation

**Pros**
 * "makes sense" and is generally easy to work with
 * We can use the ids as an index
 
**Cons**
 * Slow to traverse
```
 {
   0 : [0,1,2,3]
   1 : [0]
   2 : [0]
   3 : [0]
 }
 ```
 
 **Remark**: The indices are allowed to be not successive so 
 
```
 {
   10 : [10,1,2,3]
   1 : [10]
   2 : [10]
   3 : [10]
 }
 ```
 
 would be a valid instance, in the other two methods we would need to differentiate between
 id and "index" but in the dict representation they can be the same
 
### Problem 
With this representation we have to watch out in the edge generation step because if we generate an edge for every pair of nodes in the list
we end up with to edges per adjacent pair of nodes which is wasting memory and speed for a lot of the algorithms because we traverse "the same" edge twice.

## Optimization
We can save space for undirected graphs because if $$j \in Adj[i] \land j > i \implies i \in Adj[j**$$ for i,j indices of existing nodes.
This means that we dont have to save the nodes for which this implication is true because we can infer their existence. Sth. similiar is true for adj. matrices because, 
at leat, in the undirected case they are symmetric so we just have to save values above and including the main diagonal.


**Question** Can we design an interface which hides the fact that we use those space saving representations which also works nicely with all other graph types

**Question** Is it worth it to save this space or should we add a method which converts the adj. matrix to the "not cyclic space saving" version.


# Problem 2
 * Nodes shoule be able to contain "values", how to we connect the abstract graph representations with those values?
 * How do we save edges, and their correspoding information like labels and stuff.

# Problem 3
 * Designing a coherent and ellegant interface for the graph.
 
## Details
There are a lot of types of graphs to watch out for but we will restrict us to the following 
 * undirected graphs
 * directed graphs
 * cyclic graphs
 * graphs with self loop
 * graphs with values
 * edge labeled graphs

Also there are special cases like
 * general trees
 * binary trees
 * search trees
 * and many more
 
Our interface should make working with all those types nice and simple.
 
