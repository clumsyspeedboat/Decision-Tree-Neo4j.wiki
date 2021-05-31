## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)
## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
### [Data Analysis Results](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/wiki/Data-Analysis-:-Heart-Failure-Prediction)

***
# Decision Tree 
We have implemented the following criteria to split nodes in our Decision Trees for comparison of accuracy
* Gini Index
* Information Gain (Entropy)

We have taken (2/3)rd of our [Heart Failure Prediction Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Heart%20Failure%20Prediction.csv) to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Training%20Dataset.csv) & (1/3)rd to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Testing%20Dataset.csv)

***
## Gini Index
* depth = 5
* leaf nodes = 16

<img width="1681" alt="Gini_python" src="https://user-images.githubusercontent.com/57228346/111181560-65950200-85ae-11eb-9b32-02fb2a3e328b.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_Gini_Unpruned" src="https://user-images.githubusercontent.com/57228346/111215666-ace1b980-85d3-11eb-8941-d02936054054.PNG">

**Accuracy = 72/97 = 74.23 %**

***
## Information Gain (Entropy)
* depth = 8
* leaf nodes = 26

<img width="1681" alt="Entropy_python" src="https://user-images.githubusercontent.com/57228346/111216256-7bb5b900-85d4-11eb-87d6-1b767aa9b9ef.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_Entropy_Unpruned" src="https://user-images.githubusercontent.com/57228346/111217789-3db99480-85d6-11eb-8cac-72359570127a.PNG">

**Accuracy = 72/97 = 74.23 %**

***
## Pruning

We realized the necessity of pruning the decision trees in python as a tree with a high number of leaf nodes and depth would be prone to overfitting.
A function was used to determine the optimal pruning value for the parameter "max_depth". The final pruned trees have been made comparable to the [Decision Tree in R](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/wiki/Decision-Tree-in-R-:-Heart-Failure-Prediction)

<img width="600" alt="HeartFailure_bestEntropyandGini" src="https://user-images.githubusercontent.com/57228346/120235552-9a822e00-c25a-11eb-8792-c3c968e16b7c.png">

***
## Pruned Decision Tree: Gini Index
* depth = 3
* leaf nodes = 4

<img width="1681" alt="Gini_Pruned_python" src="https://user-images.githubusercontent.com/57228346/120235939-6c511e00-c25b-11eb-9d26-a7b01894dc03.png">

**Accuracy = 81.4 %**

***
## Pruned Decision Tree: Information Gain (Entropy)
* depth = 3
* leaf nodes = 7

<img width="1681" alt="Gini_entropy_pruned" src="https://user-images.githubusercontent.com/57228346/120236117-d8338680-c25b-11eb-891f-784f01a4e978.png">

**Accuracy = 78.4 %**

***