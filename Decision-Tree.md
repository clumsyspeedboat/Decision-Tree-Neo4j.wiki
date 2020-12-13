![Decision Tree Example](https://i.ibb.co/qnfK5v4/image-2020-12-13-152252.png)
# Definition of Decision Tree and Tree Structure
Tree-like model is an abstract data type that stores elements hierarchically.

A tree consists of:
* A set of nodes
* A set of edges, each of which connects a pair of nodes

Relationships between nodes:
* If a node is connected to other nodes that are directly below it in the tree, that node is referred to as their parent node and they are referred to as its children node.
* Each node can have up most one parent node.
* Nodes with the same parent are siblings

Type of nodes:
* A leaf node is node without children
* An interior node is a node with one or more children
* Each node in the tree is the root of a smaller tree

Path, Depth, Level and Height:
* There is exactly one path (one sequence of edges) connecting each node to the root.
* Depth of a node = # of edges on the path from it to the root
* Nodes with the same depth form a level of the tree.
* The height of a tree is the maximum depth of its nodes.

A Decision Tree is the most powerful and popular tool for classification, prediction and decision making. It uses a tree-like model, where each internal node denotes a test on an attribute, each branch represent an outcome of the test and each leaf node (terminal node) holds a class label

_source: "Decision Tree", GeeksforGeeks, https://www.geeksforgeeks.org/decision-tree/

# Decision Tree in Machine Learning
2 important steps to create a Decision Tree models are:
* **Induction** is where we actually build the tree i.e set all of the hierarchical decision boundaries based on our data. Because of the nature of training decision trees they can be prone to major overfitting.
* **Pruning** is the process of removing the unnecessary structure from a decision tree, effectively reducing the complexity to combat overfitting with the added bonus of making it even easier to interpret.


