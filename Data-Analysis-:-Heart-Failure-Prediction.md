## About the Dataset

Cardiovascular diseases (CVDs) are the number 1 cause of death globally, taking an estimated 17.9 million lives each year, which accounts for 31% of all deaths worldwide.
Heart failure is a common event caused by CVDs and this dataset contains 12 features that can be used to predict mortality by heart failure.

Most cardiovascular diseases can be prevented by addressing behavioural risk factors such as tobacco use, unhealthy diet and obesity, physical inactivity and harmful use of alcohol using population-wide strategies.

People with cardiovascular disease or who are at high cardiovascular risk (due to the presence of one or more risk factors such as hypertension, diabetes, hyperlipidaemia or already established disease) need early detection and management wherein a machine learning model can be of great help.

## Acknowledgement
```
Citation
Davide Chicco, Giuseppe Jurman: Machine learning can predict survival of patients with heart failure from serum creatinine and ejection fraction alone. BMC Medical Informatics and Decision Making 20, 16 (2020). (link)

License
CC BY 4.0

```

We have compared 3 datasets to choose from and build our Machine Learning Algorithm
* [***Heart Failure Prediction Dataset***](https://www.kaggle.com/andrewmvd/heart-failure-clinical-data) from Kaggle which seems to fulfil a lot of the criteria. It compiles demographic & pathogenic information of 299 patients for the prediction of heart failures
* [***Metaprotein Study Dataset***](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Datasets/ALL_METAPROTEINS_ALL.xlsx%20-%20SignificanceTests_%20GROUP%201%20vs%20G.csv)
* [***Biological Processes Study***](https://github.com/clumsyspeedboat/Graph-Database-Learning-Algorithms-Neo4j-/blob/main/Datasets/ALL_BIOL%20PROCESSES_ALL.xlsx%20-%20SignificanceTests_%20GROUP%201%20vs%20G.csv)

## Dataset Comparison 
![Dataset Survey](https://user-images.githubusercontent.com/57228346/102728727-c1dce280-432d-11eb-88a6-068fa24d1b43.png)

Other than having a low no. of rows in the dataset, [***Heart Failure Prediction Dataset***](https://www.kaggle.com/andrewmvd/heart-failure-clinical-data) seems like a sensible choice for building a machine learning algorithm while implementing on Neo4j

***
# R
## Variables in the Dataset

### Numeric Variables

| Variable  | Histogram  |Box Plot |
|-----------|------------|--------|
| **Age**: Numeric Age of Patient | ![Hist_Age](https://user-images.githubusercontent.com/57228346/104404735-aa270180-555b-11eb-9878-60e81e1ea340.png) |![Box_Age](https://user-images.githubusercontent.com/57228346/104404774-c75bd000-555b-11eb-8512-3cbfa31862df.png) |
| **Creatinine Phosphokinase**: Also known as creatine kinase (CK) is the enzyme that catalyzes the reaction of creatine and adenosine triphosphate (ATP) to phosphocreatine and adenosine diphosphate (ADP). The phosphocreatine created from this reaction is used to supply tissues and cells that require substantial amounts of ATP like the brain, skeletal muscles, and the heart with their required ATP. The normal CPK level is considered to be 20 to 200 IU/L. Many conditions can cause derangement in CPK levels, including rhabdomyolysis, heart disease, kidney disease, or even certain medications <br> _source: ["Creatine Phosphokinase", NCBI](https://www.ncbi.nlm.nih.gov/books/NBK546624/)_ |![Hist_CreatinineP](https://user-images.githubusercontent.com/57228346/104405032-52d56100-555c-11eb-9d8c-b1d2ff72c0bc.png) |![Box_CreatinineP](https://user-images.githubusercontent.com/57228346/104405082-726c8980-555c-11eb-9d3f-c523afdd1a69.png) |
| **Ejection Fraction**: A measurement of the percentage of blood leaving the heart each time it contracts. A reduced ejection fraction might indicate weakness of heart muscle, heart attack, heart valve problems &/or uncontrolled high blood pressure. An ejection fraction of 55 per cent or higher is considered normal. <br> _source: ["Ejection Fraction: What does it measure?", Mayo Clinic](https://www.mayoclinic.org/ejection-fraction/expert-answers/faq-20058286)_ |![Hist_EjectF](https://user-images.githubusercontent.com/57228346/104405639-c0ce5800-555d-11eb-8a47-10b969778615.png)|![Box_EjectF](https://user-images.githubusercontent.com/57228346/104405654-cc218380-555d-11eb-94f8-28c9f4156c0e.png)|
| **Platelets**: Platelets are specialized disk-shaped cells in the bloodstream that are involved in the formation of blood clots that play an important role in heart attacks, strokes, and peripheral vascular disease. The number of platelets is routinely tested as part of the complete blood count (CBC). Normal counts range from 150 000 to 450 000. <br> _source: ["Platelets and Cardiovascular Disease", Circulation](https://www.ahajournals.org/doi/full/10.1161/01.CIR.0000086897.15588.4B#:~:text=In%20cardiology%2C%20the%20most%20frequent,of%20congestive%20heart%20failure%20(diuretics))_| <img src="https://user-images.githubusercontent.com/57228346/104407747-aa76cb00-5562-11eb-86f1-4e5f6918079a.png"  width="2000"/> | <img src="https://user-images.githubusercontent.com/57228346/104407799-c4b0a900-5562-11eb-928c-5b86e8acea3a.png" width="2000"/> |
| **Serum Creatinine**: Creatinine is a waste product that forms when creatine, which is found in your muscle, breaks down. Creatinine levels in the blood can provide your doctor with information about how well your kidneys are working. People who are more muscular tend to have higher creatinine levels. Results may also vary depending on age and gender. In general, however, normal creatinine levels range from 0.9 to 1.3 mg/dL in men and 0.6 to 1.1 mg/dL in women who are 18 to 60 years old. Normal levels are roughly the same for people over 60. serum creatinine levels may be slightly elevated or higher than normal due to - dehydration, blocked urinary tract, reduced blood flow to the kidneys due to shock, congestive heart failure, or complications of diabetes <br> _source: ["Creatinine Blood Test", healthline](https://www.healthline.com/health/creatinine-blood#preparation)_| ![Hist_SerumC](https://user-images.githubusercontent.com/57228346/104408582-9a5feb00-5564-11eb-867f-06a9736e93b7.png) |![Box_SerumC](https://user-images.githubusercontent.com/57228346/104408611-a9469d80-5564-11eb-98a5-3f4cfe143359.png)|
| **Serum Sodium**: A normal blood sodium level is between 135 and 145 milliequivalents per litre (mEq/L). Hyponatremia or low serum sodium level is typically defined as a serum sodium concentration of <135 mEq/L and is one of the most common biochemical disorders featured in heart failure patients, with a prevalence close to 25%. <br> _source: ["The prognosis of heart failure patients: Does sodium level play a significant role?", NCBI](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6224129/#:~:text=Hyponatremia%20or%20low%20serum%20sodium,or%20reducing%20the%20stroke%20volume.)_| ![Hist_SerumS](https://user-images.githubusercontent.com/57228346/104409206-0a22a580-5566-11eb-9aef-4adf561c6e8d.png) | ![Box_SerumS](https://user-images.githubusercontent.com/57228346/104409235-1ad31b80-5566-11eb-910b-750c53e5d906.png) |
| **Time**: Follow up period (days)|![Hist_Time](https://user-images.githubusercontent.com/57228346/104409450-9c2aae00-5566-11eb-927f-197af9e5cea5.png)|![Box_Time](https://user-images.githubusercontent.com/57228346/104409476-a8167000-5566-11eb-8669-ea28c40ea4be.png)|

***

### Categorical(Nominal) Variables (with respect to Target Label - Death Event)

| Variable  | Bar Plot  |
|-----------|------------|
| **Anaemia** is a decrease in the total amount of red blood cells (RBCs) or haemoglobin in the blood, or a lowered ability of the blood to carry oxygen which can worsen cardiac function because it causes cardiac stress  <br> _source: ["The role of anaemia in the progression of congestive heart failure. Is there a place for erythropoietin and intravenous iron?", PubMed](https://pubmed.ncbi.nlm.nih.gov/15593047/#:~:text=The%20anemia%20itself%20can%20worsen,further%20stress%20to%20the%20heart.)_ |![Bar_Anaemia](https://user-images.githubusercontent.com/57228346/104525596-c3ce5480-5600-11eb-8ef4-5028430380ea.png)|
| **Diabetes** is a metabolic disease that causes high blood sugar. People who have Type 2 diabetes, characterized by elevated blood sugar levels, are two to four times more likely to develop heart failure than someone without diabetes. <br> _source: ["Diabetes and heart failure are linked; treatment should be too", heart.org](https://www.heart.org/en/news/2019/06/06/diabetes-and-heart-failure-are-linked-treatment-should-be-too#:~:text=People%20who%20have%20Type%202,a%20risk%20factor%20for%20diabetes.)_ |![Bar_Diabetes](https://user-images.githubusercontent.com/57228346/104526065-dd23d080-5601-11eb-9136-a2eb22db598b.png)|
| **High Blood Pressure** |![Bar_HighBP](https://user-images.githubusercontent.com/57228346/104526158-0b091500-5602-11eb-86cf-a36b8507529e.png)|
| **Sex** |![Bar_Sex](https://user-images.githubusercontent.com/57228346/104526191-207e3f00-5602-11eb-8a26-ff729936b2ca.png)|
| **Smoking** |![Bar_Smoking](https://user-images.githubusercontent.com/57228346/104526207-2b38d400-5602-11eb-988d-8126a87d06a1.png)|

***

## Correlation between Variables
### Scatter Plots  (Pairplot in Python)

![Scatter Plots](https://user-images.githubusercontent.com/57228346/104526326-60452680-5602-11eb-9974-c29a58cc59c1.png)
***
## Unsupervised Learning Algorithms

After our preliminary analysis on each variable, we decided to run Principal Component Analysis on our data, implemented on the numeric variable columns only to visualize strong correlating variables and realize their weights on the Principal Components. We have plotted a Biplot to visualize both variable loading and individual points

![PCA Biplot](https://user-images.githubusercontent.com/57228346/104845050-b997a900-58d3-11eb-803c-f40f4f4f3855.png)
***

# Python

## Class Label
<img width="600" alt="Boxplot_python" src="https://user-images.githubusercontent.com/57228346/111094795-52494e80-853c-11eb-9866-9fd648fb845f.png">

## Summary of Variables
![Data_Analysis_Heart Failure Prediction](https://user-images.githubusercontent.com/57228346/105649257-c9088a80-5eaf-11eb-83cf-0a7a2d50f342.jpeg)

## Pairplot
<img width="1149" alt="pairplot_python" src="https://user-images.githubusercontent.com/57228346/111095146-21b5e480-853d-11eb-86b4-bc5e697300b3.png">




