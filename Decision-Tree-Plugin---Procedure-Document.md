
***
# Decision Tree Plugin Procedures
Here contains all the procedures and description about them.

## Procedures to create the decision tree

## Procedures to create the decision tree
### Procedure to create the _**Information Gain**_ decision tree based on the dataset from the graph Database.
```
RETURN main.createTreeIG("DEATH_EVENT")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the graph Database. "DEATH_EVENT" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gini Index**_ decision tree based on the dataset from the graph Database.
```
RETURN main.createTreeGI("DEATH_EVENT")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the graph Database. "DEATH_EVENT" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gain Ratio**_ decision tree based on the dataset from the graph Database.
```
RETURN main.createTreeGR("DEATH_EVENT")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the graph Database. "DEATH_EVENT" is the target attribute. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gain Ratio**_ decision tree based on the dataset from the CSV file.
```
RETURN main.createTreeGRCsv("C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the CSV file. "C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT" are the paths of train and test dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Information Gain**_ decision tree based on the dataset from the CSV file.
```
RETURN main.createTreeIGCsv("C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the CSV file. "C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT" are the paths of train and test dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Procedure to create the _**Gini Index**_ decision tree based on the dataset from the CSV file.
```
RETURN main.createTreeGICsv("C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the CSV file. "C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/train.csv,C:/Users/minhd/Graph-Database-Learning-Algorithms-Neo4j-/Java Plugin/DecisionTreePlugin/data/test.csv,DEATH_EVENT" are the paths of train and test dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.