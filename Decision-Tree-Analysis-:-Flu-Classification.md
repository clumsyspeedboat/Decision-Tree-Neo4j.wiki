## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)
## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Decision%20Tree%20Codes/(Gini_gainRatio)%20_%26_Data_Analysis.ipynb)

***
# Decision Tree 
We have implemented the following algorithms of Decision Trees for comparison of accuracy
* CART
* C 4.5
* C 5.0

### Acknowledgement
```
Citation
https://github.com/yoshihiko1218/COVID19ML

```
The dataset, initially consisting of 1485 instances * 51 variables were reduced down to 13 variables. There are many null values in the dataset which is hard to handle in a dataset where symptoms variables are mostly input as strings. We got rid of most of the string variables with a lot of null values. Even after cutting the dataset down to 13 variables, there were still a lot of null values remaining. We have replaced all the null values
* with "0" in the numeric variables
* with "unknown" in the string variables

We have taken (3/4)th of our [Flu Classification Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Flu%20Classification.csv#L1) to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Training%20Set.csv) & (1/3)rd to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Testing%20Set.csv)

***
## CART - Classification & Regression Trees
* depth = 7
* leaf nodes = 15

![WhatsApp Image 2021-07-29 at 03 19 56](https://user-images.githubusercontent.com/57228346/127469125-21d3aa18-1781-45c4-b196-0f9d199d51b5.jpeg)

### Confusion Matrix: Prediction on Test Dataset

<img width="300" alt="WhatsApp Image 2021-07-29 at 03 25 47" src="https://user-images.githubusercontent.com/57228346/127469156-eb04e4ad-04b2-4c24-9a64-f94fe424ed37.jpeg">

**Accuracy = 91.9 %**

***

## Decision Tree (C 4.5)
* depth = 9
* leaf nodes = 24

![WhatsApp Image 2021-07-29 at 03 23 06](https://user-images.githubusercontent.com/57228346/127469426-4db77787-9aa9-4295-b262-f17e2acb4ffa.jpeg)

### Confusion Matrix: Prediction on Test Dataset

<img width="300" alt="WhatsApp Image 2021-07-29 at 03 26 06" src="https://user-images.githubusercontent.com/57228346/127469456-42eda709-31c7-4424-8c81-f9164794c4ca.jpeg">

**Accuracy = 92.2 %**

***

## Decision Tree (C 5.0)
* depth = 11
* leaf nodes = 26

![WhatsApp Image 2021-07-29 at 03 25 05](https://user-images.githubusercontent.com/57228346/127469641-fc97ca7d-66be-49bc-a03c-34c8bef11e65.jpeg)

### Confusion Matrix: Prediction on Test Dataset

<img width="300" alt="WhatsApp Image 2021-07-29 at 03 26 29" src="https://user-images.githubusercontent.com/57228346/127469679-603dd712-893f-493e-8312-912e439ea5ad.jpeg">

**Accuracy = 93.8 %**

***