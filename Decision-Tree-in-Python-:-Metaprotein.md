## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)
## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
### [Data Analysis Results](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/wiki/Data-Analysis-:-Heart-Failure-Prediction)

***
# Decision Tree 
We have implemented the following criteria to split nodes in our Decision Trees for comparison of accuracy
* Gini Index
* Information Gain (Entropy)

We have taken (2/3)rd of our [Metaprotein Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Heart%20Failure%20Prediction.csv) to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Training%20Dataset.csv) & (1/3)rd to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Testing%20Dataset.csv)

***
## Gini Index

<img width="1681" alt="Full Tree_gini" src="https://user-images.githubusercontent.com/56923775/115628955-ba404100-a301-11eb-8546-080a80ccf09b.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="Full Tree__conf_matrix_gini" src="https://user-images.githubusercontent.com/56923775/115628879-9c72dc00-a301-11eb-8e05-9e28a052aee1.png">

**Accuracy = 72/97 = 79.16 %**

***
## Information Gain (Entropy)

<img width="1681" alt="Full Tree_entropy" src="https://user-images.githubusercontent.com/56923775/115628752-646b9900-a301-11eb-91ce-9f0c078e52a0.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="Full Tree_conf_entropy" src="https://user-images.githubusercontent.com/56923775/115628816-806f3a80-a301-11eb-8a49-2f87b2a66718.png">

**Accuracy = 72/97 = 70.83 %**

***
