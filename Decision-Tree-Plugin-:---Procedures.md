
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

## Create the decision tree based on the data from CSV files.

### Create the _**Gain Ratio**_ decision tree.
```
RETURN main.createTreeGRCsv("training_file_path","testing_file_path")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the CSV file. "training_file_path", "testing_file_path" are the paths of the training and testing dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Create the _**Information Gain**_ decision tree.
```
RETURN main.createTreeIGCsv("training_file_path","testing_file_path")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the CSV file. "training_file_path", "testing_file_path" are the paths of the training and testing dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Create the _**Gini Index**_ decision tree.
```
RETURN main.createTreeGICsv("training_file_path","testing_file_path")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the CSV file. "training_file_path", "testing_file_path" are the paths of the training and testing dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

## Cross-Validation from nodes.
### Cross-validation from nodes for InfoGain.
```
RETURN main.cvIG("class_label","number_of_folds")
```
This procedure is used to display cross-validation time for data from the graph database for InfoGain. "class_label" is the target attribute of the dataset. "number_of_folds" defines the number of folds for the cross-validation.

### Cross-validation from nodes for GainRatio.
```
RETURN main.cvGR("class_label","number_of_folds")
```
This procedure is used to display cross-validation time for data from the graph database for GainRatio. "class_label" is the target attribute of the dataset. "number_of_folds" defines the number of folds for the cross-validation.

### Cross-validation from nodes for Gini index.
```
RETURN main.cvGI("class_label","number_of_folds")
```
This procedure is used to display cross-validation time for data from the graph database for GiniIndex. "class_label" is the target attribute of the dataset. "number_of_folds" defines the number of folds for the cross-validation.

## Cross-validation from CSV files.
### Cross-validation time for data from CSV file for Info Gain.
```
RETURN main.cvIGCsv("class_label","number_of_folds")
```
This procedure is used to display cross-validation time for data from the graph database for InfoGain. "class_label" is the target attribute of the dataset. "number_of_folds" defines the number of folds for the cross-validation.

### Cross-validation time for data from CSV file for GainRatio.
```
RETURN main.cvGRCsv("class_label","number_of_folds")
```
This procedure is used to display cross-validation time for data from the graph database for GainRatio. "class_label" is the target attribute of the dataset. "number_of_folds" defines the number of folds for the cross-validation.

### Cross-validation time for data from CSV file for Gini Index.
```
RETURN main.cvGICsv("class_label","number_of_folds")
```
This procedure is used to display cross-validation time for data from the graph database for GiniIndex. "class_label" is the target attribute of the dataset. "number_of_folds" defines the number of folds for the cross-validation.

## Confusion matrix of the decision tree.
### Confusion matrix of the decision tree based on Gain Ratio (without tree visualization).
```
RETURN main.confmGR("train_path", "test_path")
```
This procedure retrieves the confusion matrix of the decision tree based on GainRatio. "path" is the path of the CSV file

### Confusion matrix of decision tree based on Gini Index (without tree visualization).
```
RETURN main.confmGI("train_path", "test_path")
```
This procedure retrieves the confusion matrix of the decision tree based on GiniIndex. "path" is the path of the CSV file

### Confusion matrix of decision tree based on Information Gain (without tree visualization).
```
RETURN main.confmIG("train_path", "test_path")
```
This procedure retrieves the confusion matrix of the decision tree based on Information Gain. "path" is the path of the CSV file