# Steps :
1. Run Decision Tree procedure - map two sets of CSV file paths for training and testing respectively



### Create the _**Gain Ratio**_ decision tree.
```
RETURN main.createTreeGRcsv("training_file_path","testing_file_path")
```
Procedure to create the _**Gain Ratio**_ DT based on the dataset from the CSV file. "training_file_path", "testing_file_path" are the paths of the training and testing dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Create the _**Information Gain**_ decision tree.
```
RETURN main.createTreeIGcsv("training_file_path","testing_file_path")
```
Procedure to create the _**Information Gain**_ DT based on the dataset from the CSV file. "training_file_path", "testing_file_path" are the paths of the training and testing dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.

### Create the _**Gini Index**_ decision tree.
```
RETURN main.createTreeGIcsv("training_file_path","testing_file_path")
```
Procedure to create the _**Gini Index**_ DT based on the dataset from the CSV file. "training_file_path", "testing_file_path" are the paths of the training and testing dataset. After running the procedure, it will create the DT in Neo4j and also display the prediction time, generate time, confusion matrix and accuracy.