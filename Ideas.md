# Data Structures

Think about the whole Graph, GraphVisual, Tree thing because I think the current system kind of sucks.

Example: Convert a given BT to a BST. The problem is that all graphs are represented by and adj. List/Matrix at the moment and I am not sure if most of the Tree algorithms can be implement elegantly(?)/efficiently on such a data structure, so I have to decide if it makes sense to transform to a tree class like

```Python
#TODO Does its make sense that this class inherits from GraphVisual(ofc we should refactor GraphVisual in that case).
#Stupid idea I only want to executre the algos. on this representation, when I want to draw the drew I will convert it back to a GraphVisual

class Tree()
    # TODO Move build_tree and helper into one function
    def __init__(self, node_adj_list: List[GraphNode]):
        #TODO Check if graph can be represented as a tree(see definition)
        self.adj_list = node_adj_list
        self.root = build_tree()

    def build_tree(self):
        root = Tree_node(None, 
            id=self.node_list[0].id,
            value=self.node_list[0].value
        )
        root_children: List[TreeNode] = self.helper(root, self.node_adj_list[0]) 
        root.set_children(root_children)
        return root

    def helper(self, parent, children: List[GraphNode]):
        if len(children) == 0:
            return TreeNode(parent, [])
        else:
            for node in children:
                tree_node = TreeNode(parent)
                    id=node.id
                    value=node.value
                )
                tree_node_children = self.helper(tree_node, self.node_adj_list[node.id])
                tree_node.set_children(tree_node_children)
                children.append(tree_node)
            return tree_node

    def to_adj_..():
        return a tree converted to an adj_thingy     

class TreeNode():
    def __init__(parent: TreeNode, children=list(), id: int, value);
        self.id = id
        self.value = value
        self.parent = parent
        self.children = children
    
    def set_children(children):
        self.children = children
```

We would then implement all those tree algorithms on the tree class, this class could also be used as a base class for things like AVL, B, BST and other kinds of trees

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