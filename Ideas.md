# Data Structures

Think about the whole Graph, GraphVisual, Tree thing because I think the current system kind of sucks.

Example: Convert a given BT to a BST. The problem is that all graphs are represented by and adj. List/Matrix at the moment and I am not sure if most of the Tree algorithms can be implement elegantly(?)/efficiently on such a data structure, so I have to decide if it makes sense to transform to a tree class like

```Python
#TODO Does its make sense that this class inherits from GraphVisual(ofc we should refactor GraphVisual in that case).
#Stupid idea I only want to executre the algos. on this representation, when I want to draw the drew I will convert it back to a GraphVisual
class TreeNode:
    def __init__(self, parent, id: int, value, children):
        self.id = id
        self.value = value
        self.parent = parent
        self.children = children

    def set_children(self, children):
        self.children = children

class Tree:
    # TODO Define Iterator behavior
    def __init__(self, root, node_adj_list):
        #TODO Check if graph can be represented as a tree(see definition)
        #This check could be make while building the tree in build tree(tink of cycle detention with dfs)
        #At least the acyclic check can be made while building, the connectedness check hase to be made after the build step

        self.node_adj_list = node_adj_list
        self.root = self.build_tree(parent_=None, children=self.node_adj_list[0],id_=root.id, value_=root.value)

        for x in (self.root.children):
            print(x.id)

    def build_tree(self, parent_, children, id_, value_) -> TreeNode:
        print("CHIL", children)
        if len(children) == 0:
            return TreeNode(parent_, id_, value_, [])
        else:
            tree_node =  TreeNode(None, id_, value_, [])
            tree_node_children = list()
            for node in children:
                print("node", node)
                tree_node_child = self.build_tree(parent_=tree_node, children=self.node_adj_list[node.id], id_=node.id, value_=node.value)
                tree_node_children.append(tree_node_child)
            tree_node.set_children(tree_node_children)
            return tree_node

    def to_adj_():
        pass
        # return a tree converted to an adj_thingy

```

We would then implement all those tree algorithms on the tree class, this class could also be used as a base class for things like AVL, B, BST and other kinds of trees

## Iterator for Tree
https://stackoverflow.com/questions/6914803/python-iterator-through-tree-with-list-of-children
https://brewing.codes/2017/01/10/efficient-iterators-in-python/
**Advantages** 

* Ease of implementation for all the algorithms

**Disadvantages** 

* Efficiency: the conversion to and from the tree representation seems like it would be not really efficient


## List of Data Structures And Supported Algorithms

I have to think about if and how I want to visualize all those algorithms, there must be some kind of general system to animate them

* Tree
  * Preorder tree walk Theta(n)
  * Inorder tree walk Theta(n)
  * Postorder tree walk Theta(n)
  * add_Node(Not on tree representation)
  * remove_Node(Not on tree representation) 
  * search_Node(DFS and BFS) O(n) 
  * maximum O(n)
  * minimum O(n)
  * to_bst()
  * to_red_black_tree()

The last two methods of course can fail if the tree is not a binary tree, which whe should check first.

* Binary Search Tree
  * Inorder tree walk Theta(n)
  * add_Node(Not on tree representation)
  * remove_Node(Not on tree representation)
  * search_Node O(h) 
  * maximum O(h)
  * minimum O(h)

* Red Black Tree
  * Inorder tree walk Theta(n)
  * add_Node(Not on tree representation)
  * remove_Node(Not on tree representation)
  * search_Node O(log(n))
  * maximum O(log(n))
  * minimum O(log(n))

## Definitons

#### Tree [CLRS, Appendix B]
Let G be a graph, G is a **Tree** iff G is a connected, acyclic undirected graph.

### Binary Search Tree [CLRS, Ch. 13]
Let T be a tree, T is a **BST** iff for all nodes x,y in T, that if x is left of y then x.value <= y.value or if x is right of y then x.value >= y.value.

### Red-Black Tree [CLRS, Ch. 13]
A **red-black tree** is a BST which satisfies:

 1. Every node is either read or black
 2. The root is black
 3. Every leaf(NIL) is black
 4. If a node is red, then both its children are black
 5. For each node, all simple paths from the node to the descendant leaves contain the same number of black nodes

## Drawing Algorithms

### Misc.
Spectral graph drawing: http://www.cis.upenn.edu/~cis515/cis515-15-graph-drawing.pdf

http://www.cs.yale.edu/homes/spielman/561/

### BT, BST