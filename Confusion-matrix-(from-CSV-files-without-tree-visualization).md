# Steps
1. Run confusion matrix procedure - map two sets of CSV file paths for training and testing respectively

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