## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Decision%20Tree%20Codes/(Gini_Entropy)%20_%26_Data_Analysis.ipynb)

***
# Decision Tree 
We have implemented the following algorithms of Decision Trees for comparison of accuracy
* CART
* C 4.5
* C 5.0

### [Metaprotein Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Dataset_Metaprotein.csv)

Metaproteins as rows and, patient data of three types with samples from each being tested for the presence of metaproteins in columns (along with metaprotein demographics)

To suit our decision tree model, we removed the demographic columns from the dataset and have transposed the data frame to turn metaproteins into columns/variables & patients as rows. 

We created a class label "Patient type" which has 3 factors - C, UC & CD

The metaprotein dataset has 2970 variables and 48 instances after the removal of demographic information and the addition of the class label. A vast majority of these variables are completely filled with 0 and they have an adverse effect on the accuracy of decision tree algorithms. We have chosen the 50 most abundant variables in the dataset and created our algorithms with them.

### [Metaprotein Dataset with 50 most abundant variables](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Metaprotein_50.csv)

We have taken half (1/2) of our Metaprotein Dataset to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Training%20Set.csv) & (1/2) to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%202%20-%20Metaprotein/Testing%20Set.csv)

***

## CART - Classification & Regression Trees
* depth = 1
* leaf nodes = 2

![CART_Metaprotein](https://user-images.githubusercontent.com/57228346/115481336-b1416800-a24c-11eb-9f93-d7040e69d52f.png)

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="CART_Metaprotein_cm" src="https://user-images.githubusercontent.com/57228346/115481470-f5cd0380-a24c-11eb-9828-a8433eb1c3ca.PNG">

**Accuracy = 15/24 = 62.5 %**

***

## Decision Tree (C 4.5)
* depth = 2
* leaf nodes = 3

![C4 5_Metaprotein](https://user-images.githubusercontent.com/57228346/115483706-97eeea80-a251-11eb-8caf-0e40ad0642cf.PNG)

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="C4 5_Metaprotein_cm" src="https://user-images.githubusercontent.com/57228346/115482329-b8697580-a24e-11eb-846a-ae2c3728c0e1.PNG">

**Accuracy = 17/24 = 70.8 %**

***

## Decision Tree (C 5.0)
* depth = 2
* leaf nodes = 3

![C4 5_Metaprotein](https://user-images.githubusercontent.com/57228346/115483706-97eeea80-a251-11eb-8caf-0e40ad0642cf.PNG)

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="C4 5_Metaprotein_cm" src="https://user-images.githubusercontent.com/57228346/115482329-b8697580-a24e-11eb-846a-ae2c3728c0e1.PNG">

**Accuracy = 17/24 = 70.8 %**

***