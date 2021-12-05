![DTP_Methodology](https://user-images.githubusercontent.com/19682074/141226264-6815a517-2221-42a6-b393-44725b89afbc.PNG)

# Steps
1. Query data - map training and testing data OR split 1 set of nodes into training and testing by defining ratio for training
2. Run decision tree procedure - mention the class label (target attribute)

***
# Decision Tree Plugin Procedures
Here contains all the procedures and descriptions of DTP.

## Query data.
### Procedure to query training data.
```
RETURN main.queryTrainData("node")
```
This procedure is used to query the training dataset from Neo4j and populate the global trainDataList in Java Code. "node" stand for the name of the node in Neo4j that the user would like to query.

### Query testing data.
```
RETURN main.queryTestData("node")
```
This procedure is used to query the testing dataset from Neo4j and populate the global testDataList in Java Code. "note" stand for the name of the node in Neo4j that the user would like to query.

### Query and auto split data.
```
RETURN main.queryAutoSplitData("node","train_ratio")
```
This procedure is used to query the nodes from the Neo4j graph database and split the data based on the training ratio given. "node" stand for the name of the node in Neo4j that the user would like to query. "train_ratio" is the ratio of the training dataset (example: 0.7)

## Create the decision tree based on nodes from the graph Database.
### Create the _**Information Gain**_ decision tree.
```
RETURN main.createTreeIG("class_label")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the Graph Database. "class_label" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Create the _**Gini Index**_ decision tree.
```
RETURN main.createTreeGI("class_label")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the Graph Database. "class_label" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Create the _**Gain Ratio**_ decision tree.
```
RETURN main.createTreeGR("class_label")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the Graph Database. "class_label" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

