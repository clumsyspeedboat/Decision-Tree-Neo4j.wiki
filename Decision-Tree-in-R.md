## [Click for R code](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Decision%20Tree%20Codes/Decision_Tree.R)

## Unsupervised Learning Algorithms

Before building our decision tree model in R, we have done our data analysis beforehand.
[Click here to see our analysis results](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/wiki/Data-Analysis-:-Heart-Failure-Prediction)

After our preliminary analysis on each variable, we decided to run Principal Component Analysis on our data, implemented on the numeric variable columns only to visualize strong correlating variables and realize their weights on the Principal Components. We have plotted a Biplot to visualize both variable loading and individual points

![PCA Biplot](https://user-images.githubusercontent.com/57228346/104845050-b997a900-58d3-11eb-803c-f40f4f4f3855.png)

***
## Decision Tree (CART)

We have implemented our first Decision Tree in CART for comparison with C5.0 dataset at hand
* We have taken (2/3)rd of our dataset to be used as Training Dataset & (1/3)rd of our dataset to be used as Testing Dataset
* Gini Index has been used for an optimal split in nodes

![Decision Tree_R_Cart](https://user-images.githubusercontent.com/57228346/104852712-d2688480-58fc-11eb-938b-15552de24461.png)

We can definitely notice overfitting as it has yet to be pruned. We tried to measure the accuracy by making predictions out of the algorithm using the Testing Set

### Confusion Matrix

![ConfMatr_CART](https://user-images.githubusercontent.com/57228346/104853313-49ebe300-5900-11eb-97c7-eff05cf4c54e.PNG)

**Accuracy = (59+19)/(59+19+4+12) = 82.98 %**

***

## Decision Tree (C5.0)

![Decision Tree_R_C5](https://user-images.githubusercontent.com/57228346/104853367-a949f300-5900-11eb-975c-305bb38932b1.PNG)

### Confusion Matrix

![ConfMatr_C5](https://user-images.githubusercontent.com/57228346/104853510-a7346400-5901-11eb-8735-7a0f8f8a215c.PNG)

**Accuracy = (56+14)/(56+14+7+17) = 74.47 %**

***
There is a significant decrease in accuracy in C 5.0 from CART & this is mainly due to the higher number of leaf nodes present in the C 5.0 model than in CART. Without any pruning being performed on either of the models, the higher number of leaf nodes causes the Training Dataset to overfit & the Testing Dataset to underfit for C 5.0