![DTP_Methodology](https://user-images.githubusercontent.com/19682074/141226264-6815a517-2221-42a6-b393-44725b89afbc.PNG)

# Steps
1. [Query data](https://github.com/clumsyspeedboat/Decision-Tree-Neo4j/wiki/Query-nodes-from-Neo4j) - map training and testing data OR split 1 set of nodes into training and testing by defining ratio for training
2. Run decision tree procedure - mention the class label (target attribute)


## Create the decision tree based on nodes from the graph Database.
### Create the _**Information Gain**_ decision tree.
```
RETURN main.createTreeIG("targetAttribute","prune","max_depth")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the Graph Database. "class_label" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

"prune": "True" if you want to prune the tree and "False" otherwise.

"max_depth": "depth level" when you want to prune and "0" otherwise. For example "3" for a depth level of 3.

### Create the _**Gini Index**_ decision tree.
```
RETURN main.createTreeGI("targetAttribute","prune","max_depth")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the Graph Database. "class_label" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

"prune": "True" if you want to prune the tree and "False" otherwise.

"max_depth": "depth level" when you want to prune and "0" otherwise. For example "3" for a depth level of 3.

### Create the _**Gain Ratio**_ decision tree.
```
RETURN main.createTreeGR("targetAttribute","prune","max_depth")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the Graph Database. "class_label" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

"prune": "True" if you want to prune the tree and "False" otherwise.

"max_depth": "depth level" when you want to prune and "0" otherwise. For example "3" for a depth level of 3.

