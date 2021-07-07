## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)
### [Data Analysis Results](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/wiki/Data-Analysis-:-Heart-Failure-Prediction)

***
# Decision Tree 
We have implemented the following algorithms of Decision Trees for comparison of accuracy
* CART
* C 4.5
* C 5.0

We have taken (2/3)rd of our [Heart Failure Prediction Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Heart%20Failure%20Prediction.csv) to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Training%20Dataset.csv) & (1/3)rd to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Testing%20Dataset.csv)

***
## CART - Classification & Regression Trees
* depth = 3
* leaf nodes = 4

![Decision_Tree_R_Cart](https://user-images.githubusercontent.com/57228346/108476718-a7be7280-7292-11eb-97a6-e1c0c5a5ae1f.png)

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_CART_C5" src="https://user-images.githubusercontent.com/57228346/108479109-9cb91180-7295-11eb-8d58-5e2b1ce3cfb4.PNG">

**Accuracy = (55+23)/(55+23+8+11) = 80.41 %**

***

## Decision Tree (C 4.5)
* depth = 6
* leaf nodes = 7

![Decision_Tree_C4 5](https://user-images.githubusercontent.com/57228346/108542374-f0eae280-72e3-11eb-928f-3817b3920727.png)

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_C4 5" src="https://user-images.githubusercontent.com/57228346/108543318-34921c00-72e5-11eb-819e-c2e54be4cb09.PNG">

**Accuracy = (56+20)/(56+20+7+14) = 78.35 %**

***

## Decision Tree (C 5.0)
* depth = 5
* leaf nodes = 6

![Decision_Tree_R_C5 0](https://user-images.githubusercontent.com/57228346/108542642-49ba7b00-72e4-11eb-874d-cd00db06ddec.png)

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="ConfMatr_CART_C5" src="https://user-images.githubusercontent.com/57228346/108479109-9cb91180-7295-11eb-8d58-5e2b1ce3cfb4.PNG">

**Accuracy = (55+23)/(55+23+8+11) = 80.41 %**

***
There is a slight decrease in accuracy in C 4.5 from CART (also C 5.0) & this might be due to the higher number of leaf nodes present in the C 5.0 model than in CART. Without any pruning being performed on either of the models, the higher number of leaf nodes causes the Training Dataset to overfit & the Testing Dataset to underfit for C 4.5