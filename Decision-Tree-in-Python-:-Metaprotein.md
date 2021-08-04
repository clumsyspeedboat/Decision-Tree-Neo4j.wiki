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
* depth = 3
* leaf nodes = 5

<img width="1681" alt="Full Tree_gini" src="https://user-images.githubusercontent.com/19682074/128267399-809b739d-d24d-4fee-af55-13330ddb2216.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="Full Tree__conf_matrix_gini" src="https://user-images.githubusercontent.com/19682074/128267540-b2f7d645-bc31-4ed8-9639-1750c64d0976.PNG">

**Accuracy  = 75 %**

***
## Information Gain (Entropy)
* depth = 3
* leaf nodes = 5

<img width="1681" alt="Full Tree_entropy" src="https://user-images.githubusercontent.com/19682074/128267675-ff3c977b-1546-4bab-9a58-7ff93c58ad26.PNG">

### Confusion Matrix: Prediction on Test Dataset

<img width="400" alt="Full Tree_conf_entropy" src="https://user-images.githubusercontent.com/19682074/128267759-25025dc4-3b44-401b-990b-3c211a8d1ab2.PNG">

**Accuracy = 66.66666667 %**
