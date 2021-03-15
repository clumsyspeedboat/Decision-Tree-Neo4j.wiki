## [Click for Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)
## [Click for R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
### [Click here to see Data Analysis Results](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/wiki/Data-Analysis-:-Heart-Failure-Prediction)

***
# Decision Tree 
We have implemented the following criteria to split nodes in our Decision Trees for comparison of accuracy
* Gini Index
* Information Gain (Entropy)

We have taken (2/3)rd of our [Heart Failure Prediction Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Heart%20Failure%20Prediction.csv) to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Training%20Dataset.csv) & (1/3)rd to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Testing%20Dataset.csv)

***
## Gini Index

<img width="1681" alt="Gini_python" src="https://user-images.githubusercontent.com/57228346/111181560-65950200-85ae-11eb-9b32-02fb2a3e328b.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_Gini_Unpruned" src="https://user-images.githubusercontent.com/57228346/111215666-ace1b980-85d3-11eb-8941-d02936054054.PNG">

**Accuracy = 72/97 = 80.41 %**

***
## Information Gain (Entropy)

<img width="1681" alt="Entropy_python" src="https://user-images.githubusercontent.com/57228346/111216256-7bb5b900-85d4-11eb-87d6-1b767aa9b9ef.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_Entropy_Unpruned" src="https://user-images.githubusercontent.com/57228346/111217789-3db99480-85d6-11eb-8cac-72359570127a.PNG">

**Accuracy = 72/97 = 80.41 %**

***