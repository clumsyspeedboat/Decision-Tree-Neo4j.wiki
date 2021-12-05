![DTP_Methodology](https://user-images.githubusercontent.com/19682074/141226264-6815a517-2221-42a6-b393-44725b89afbc.PNG)

# Steps :
1. Run Decision Tree procedure - map two sets of CSV file paths for training and testing respectively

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