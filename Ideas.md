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
  * Inorder tree walk
  * add_Node
  * remove_Node
  * search_Node


## Definitons
Let T be a tree, 
    $$ T is a BST iff \forall $$