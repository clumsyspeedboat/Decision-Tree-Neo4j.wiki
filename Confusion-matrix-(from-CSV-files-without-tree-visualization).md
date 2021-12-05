# Steps
1. Run confusion matrix procedure - map two sets of CSV file paths for training and testing respectively

### Confusion matrix of the decision tree based on Gain Ratio (without tree visualization).
```
RETURN main.confmGR("training_file_path", "testing_file_path")
```
This procedure retrieves the confusion matrix of the decision tree based on Gain Ratio from CSV file paths.

### Confusion matrix of decision tree based on Gini Index (without tree visualization).
```
RETURN main.confmGI("training_file_path", "testing_file_path")
```
This procedure retrieves the confusion matrix of the decision tree based on Gini Index from CSV file paths.

### Confusion matrix of decision tree based on Information Gain (without tree visualization).
```
RETURN main.confmIG("training_file_path", "testing_file_path")
```
This procedure retrieves the confusion matrix of the decision tree based on Information Gain from CSV file paths.