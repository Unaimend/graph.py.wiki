# Data Structures

Example: Convert a given BT to a BST. The problem is that all graphs are represented by and adj. List/Matrix at the moment and I am not sure if most of the Tree algorithms can be implement elegantly(?)/efficiently on such a data structure, so I have to decide if it makes sense to transform to a tree class like

```Python
class Tree()
    def __init__(self.adj_list, self.adj_matrix):
        somehow convert adj_.. to a tree

    def to_adj_..():
        return a tree converted to an adj_thingy     
```

We would then implement all those tree algorithms on the tree class, this class could also be used as a base class for things like AVL, B, BST and other kinds of trees

**Advantages** 

* Ease of implementation for all the algorithms

**Disadvantages** 

* Efficiency: the conversion to and from the tree representation seems like it would be not really efficient


## List of Data Structures And Supported Algorithms

I have to think about if and how I want to visualize all those algorithms, there must be some kind of gneral system to animate them

* Binary Search Tree
  * Inorder tree walk Theta(n)
  * add_Node
  * remove_Node 
  * search_Node O(h)
  * maximum O(h)
  * minimum O(h)

* Red Black Tree
  * Inorder tree walk Theta(n)
  * add_Node
  * remove_Node 
  * search_Node O(log(h))
  * maximum O(log(n))
  * minimum O(log(n))

## Definitons

#### Tree
Let G be a graph, G is a **Tree** iff G is a connected, acyclic undirected graph.

### Binary Search Tree
Let T be a tree, T is a **BST** iff for all nodes x,y in T, that if x is left of y then x.value <= y.value or if x is right of y then x.value >= y.value

### Red-Black Tree [CLRS, Ch. 13]
A **red-black tree** is a BST which satisfies:

 1. Every node is either read or black
 2. The root is black
 3. Every leaf(NIL) is black
 4. If a node is red, then both its children are black
 5. For each node, all simple paths from the node to the descendant leaves contain the same number of black nodes