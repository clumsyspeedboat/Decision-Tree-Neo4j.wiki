
***
# Decision Tree Plugin Procedures
Here contains all the procedures and description about them.

## Procedures to query data.
### Procedure to query train data.
```
RETURN main.queryTrainData("nodeType")
```
This procedure is used to query the training dataset from Neo4j and populate the global trainDataList in Java Code. "noteType" stand for the type/name of the node in Neo4j that the user would like to query.

### Procedure to query testdata.
```
RETURN main.queryTestData("nodeType")
```
This procedure is used to query the testing dataset from Neo4j and populate the global testDataList in Java Code. "noteType" stand for the type/name of the node in Neo4j that the user would like to query.

### Procedure to query and auto split data.
```
RETURN main.queryAutoSplitData("nodeType","trainRatio")
```
This procedure is used to query the nodes from Neo4j graph database and split the data based on training ratio given. "noteType" stand for the type/name of the node in Neo4j that the user would like to query. "trainRatio" the ratio of training dataset (example: 0.7)

## Procedures to create the decision tree based on nodes from the graph Database.
### Procedure to create the _**Information Gain**_ decision tree.
```
RETURN main.createTreeIG("DEATH_EVENT")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the graph Database. "DEATH_EVENT" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gini Index**_ decision tree.
```
RETURN main.createTreeGI("DEATH_EVENT")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the graph Database. "DEATH_EVENT" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gain Ratio**_ decision tree.
```
RETURN main.createTreeGR("DEATH_EVENT")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the graph Database. "DEATH_EVENT" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

## Procedures to create the decision tree based on the data from the CSV files.

### Procedure to create the _**Gain Ratio**_ decision tree.
```
RETURN main.createTreeGRCsv("C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the CSV file. "C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT" are the paths of train and test dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Information Gain**_ decision tree.
```
RETURN main.createTreeIGCsv("C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the CSV file. "C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT" are the paths of train and test dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gini Index**_ decision tree.
```
RETURN main.createTreeGICsv("C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the CSV file. "C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv, C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv, DEATH_EVENT" are the paths of train and test dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

## Procedures for Cross-Validation from nodes.
### Procedure to display cross-validation from nodes for InfoGain.
```
RETURN main.cvIG("target","numberOfFold")
```
This procedure is used to display cross-validation time for data from the graph database for InfoGain. "target" is the target attribute of the dataset. "numberOfFold" is how many folds of the cross-validation.

### Procedure to display cross-validation from nodes for GainRatio.
```
RETURN main.cvGR("target","numberOfFold")
```
This procedure is used to display cross-validation time for data from the graph database for GainRatio. "target" is the target attribute of the dataset. "numberOfFold" is how many folds of the cross-validation.

### Procedure to display cross-validation from nodes for Gini index.
```
RETURN main.cvGI("target","numberOfFold")
```
This procedure is used to display cross-validation time for data from the graph database for GiniIndex. "target" is the target attribute of the dataset. "numberOfFold" is how many folds of the cross-validation.

## Procedures to display cross-validation from CSV files.
### Procedure to display cross-validation time for data from CSV file for Info Gain.
```
RETURN main.cvIGCsv("target","numberOfFold")
```
This procedure is used to display cross-validation time for data from the graph database for InfoGain. "target" is the target attribute of the dataset. "numberOfFold" is how many folds of the cross-validation.

### Procedure to display cross-validation time for data from CSV file for GainRatio.
```
RETURN main.cvGRCsv("target","numberOfFold")
```
This procedure is used to display cross-validation time for data from the graph database for GainRatio. "target" is the target attribute of the dataset. "numberOfFold" is how many folds of the cross-validation.

### Procedure to display cross-validation time for data from CSV file for Gini index.
```
RETURN main.cvGICsv("target","numberOfFold")
```
This procedure is used to display cross-validation time for data from the graph database for GiniIndex. "target" is the target attribute of the dataset. "numberOfFold" is how many folds of the cross-validation.

## Procedures to retrieve the confusion matrix of the decision tree.
### Procedures to retrieve the confusion matrix of the decision tree based on GainRatio.
```
RETURN main.confmGR("train_path", "test_path")
```
This procedure retrieves the confusion matrix of decision tree based on GainRatio. "path" is the path of the csv file

### Procedures to retrieves the confusion matrix of decision tree based on GiniIndex.
```
RETURN main.confmGI("train_path", "test_path")
```
This procedure retrieves the confusion matrix of decision tree based on GiniIndex. "path" is the path of the csv file

### Procedures to retrieves the confusion matrix of decision tree based on InformationGain.
```
RETURN main.confmIG("train_path", "test_path")
```
This procedure retrieves the confusion matrix of decision tree based on InformationGain. "path" is the path of the csv file