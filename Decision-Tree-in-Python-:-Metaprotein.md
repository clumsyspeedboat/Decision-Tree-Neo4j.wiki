## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)
## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)

***
# Decision Tree 
We have implemented the following criteria to split nodes in our Decision Trees for comparison of accuracy
* Gini Index
* Information Gain (Entropy)

### [Metaprotein Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Metaprotein/Dataset_Metaprotein.csv)

Metaproteins as rows and, patient data of three types with samples from each being tested for the presence of metaproteins in columns (along with metaprotein demographics)

To suit our decision tree model, we removed the demographic columns from the dataset and have transposed the data frame to turn metaproteins into columns/variables & patients as rows. 

We created a class label "Patient type" which has 3 factors - C, UC & CD

The metaprotein dataset has 2970 variables and 48 instances after the removal of demographic information and the addition of the class label. A vast majority of these variables are completely filled with 0 and they have an adverse effect on the accuracy of decision tree algorithms. We have chosen the 50 most abundant variables in the dataset and created our algorithms with them.

### [Metaprotein Dataset with 50 most abundant variables](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Metaprotein_50.csv)

We have taken half (1/2) of our Metaprotein Dataset to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Training%20Set.csv) & (1/2) to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Testing%20Set.csv)

***
## Gini Index
* depth = 2
* leaf nodes = 4

<img width="1681" alt="Full Tree_gini" src="https://user-images.githubusercontent.com/56923775/115628955-ba404100-a301-11eb-8546-080a80ccf09b.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="Full Tree__conf_matrix_gini" src="https://user-images.githubusercontent.com/56923775/115628879-9c72dc00-a301-11eb-8e05-9e28a052aee1.png">

**Accuracy = 19/24 = 79.16 %**

***
## Information Gain (Entropy)
* depth = 2
* leaf nodes = 4

<img width="1681" alt="Full Tree_entropy" src="https://user-images.githubusercontent.com/56923775/115628752-646b9900-a301-11eb-91ce-9f0c078e52a0.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="Full Tree_conf_entropy" src="https://user-images.githubusercontent.com/56923775/115628816-806f3a80-a301-11eb-8a49-2f87b2a66718.png">

**Accuracy = 17/24 = 70.83 %**

***
## Pruning
 A tree that is too large risks overfitting the training data and poorly generalizing to new samples. We realized the necessity of pruning the decision trees by tuning parameters namely, "max_depth" and "max_leaf_nodes".

<img width="600" alt="metaprotein_bestEntropyandGini" src="https://user-images.githubusercontent.com/56923775/120396494-ee624500-c336-11eb-9ac7-64d54a2c3ccb.PNG">

***
## Pruned Decision Tree: Gini Index
* depth = 1
* leaf nodes = 2

<img width="1681" alt="pruned_gini" src="https://user-images.githubusercontent.com/56923775/120396636-34b7a400-c337-11eb-9879-ca129d9e1088.PNG">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="pruned_gini_conf" src="https://user-images.githubusercontent.com/56923775/120396979-cc1cf700-c337-11eb-998e-de578f5e8aba.PNG">

**Accuracy = 54.1 %**

***
## Pruned Decision Tree: Information Gain (Entropy)
* depth = 2
* leaf nodes = 3

<img width="1681" alt="pruned_ent" src="https://user-images.githubusercontent.com/56923775/120397197-2453f900-c338-11eb-99a7-4df1840f78a7.PNG">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="pruned_entropy_cf" src="https://user-images.githubusercontent.com/56923775/120397839-5ade4380-c339-11eb-872f-baf6eb8bfebd.PNG">

**Accuracy = 70.8 %**

***
