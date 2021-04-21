## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)
## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
### [Data Analysis Results](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/wiki/Data-Analysis-:-Heart-Failure-Prediction)

***
# Decision Tree 
We have implemented the following criteria to split nodes in our Decision Trees for comparison of accuracy
* Gini Index
* Information Gain (Entropy)

### [Metaprotein Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Dataset_Metaprotein.csv)

Metaproteins as rows and, patient data of three types with samples from each being tested for the presence of metaproteins in columns (along with metaprotein demographics)

To suit our decision tree model, we removed the demographic columns from the dataset and have transposed the data frame to turn metaproteins into columns/variables & patients as rows. 

We created a class label "Patient type" which has 3 factors - C, UC & CD

### [Metaprotein Dataset after pre-processing](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Metaprotein_Pre_processed.csv)

We have taken half (1/2) of our Metaprotein Dataset to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Training%20Dataset.csv) & (1/2) to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Testing%20Dataset.csv)

***
## Gini Index

<img width="1681" alt="Full Tree_gini" src="https://user-images.githubusercontent.com/56923775/115628955-ba404100-a301-11eb-8546-080a80ccf09b.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="Full Tree__conf_matrix_gini" src="https://user-images.githubusercontent.com/56923775/115628879-9c72dc00-a301-11eb-8e05-9e28a052aee1.png">

**Accuracy = 19/24 = 79.16 %**

***
## Information Gain (Entropy)

<img width="1681" alt="Full Tree_entropy" src="https://user-images.githubusercontent.com/56923775/115628752-646b9900-a301-11eb-91ce-9f0c078e52a0.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="Full Tree_conf_entropy" src="https://user-images.githubusercontent.com/56923775/115628816-806f3a80-a301-11eb-8a49-2f87b2a66718.png">

**Accuracy = 17/24 = 70.83 %**

***
