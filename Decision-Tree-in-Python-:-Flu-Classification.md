## [Python code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Decision%20Tree%20Codes/(Gini_gainRatio)%20_%26_Data_Analysis.ipynb)
## [R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%201%20-%20Heart%20Failure%20Prediction/Decision%20Tree%20Codes/(CART_C4.5_C%205.0)_%26_Data_Analysis.R)

***
# Decision Tree 
We have implemented the following algorithms of Decision Trees for comparison of accuracy
* CART
* C 4.5
* C 5.0

### Acknowledgement
```
https://github.com/yoshihiko1218/COVID19ML
```
The dataset, initially consisting of 1485 instances * 51 variables were reduced down to 13 variables. There are many null values in the dataset which is hard to handle in a dataset where symptoms variables are mostly input as strings. We got rid of most of the string variables with a lot of null values. Even after cutting the dataset down to 13 variables, there were still a lot of null values remaining. We have replaced all the null values
* with "0" in the numeric variables
* with "unknown" in the string variables

We have taken (3/4)th of our [Flu Classification Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Flu%20Classification.csv#L1) to be used as [Training Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Training%20Set.csv) & (1/3)rd to be used as [Testing Dataset](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j/blob/main/Dataset%203%20-%20Flu%20Classification/Testing%20Set.csv)

***

## Gini Index
* depth = 
* leaf nodes = 

<img width="1681" alt="flu_gini" src="https://user-images.githubusercontent.com/57228346/128077064-ec739f59-3b8e-4468-8d28-34f1884a467b.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="CART_Metaprotein_cm" src="https://user-images.githubusercontent.com/57228346/128101132-c31abd0e-cc7e-4a83-b677-132378848109.JPG">

**Accuracy = 86.6 %**

***
## Information Gain (Entropy)
* depth = 
* leaf nodes = 

<img width="1681" alt="flu_ig" src="https://user-images.githubusercontent.com/57228346/128077066-ba7e103d-ceef-4057-bb73-2f726a80493d.png">

### Confusion Matrix: Prediction on Test Dataset

<img width="600" alt="WhatsApp Image 2021-07-29 at 03 26 06" src="![cf_entropy](https://user-images.githubusercontent.com/57228346/128101127-0f80e44f-7731-4e2c-b857-723640b54dfa.JPG)">

**Accuracy = 92.2 %**

***

