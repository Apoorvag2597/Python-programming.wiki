# PYTHON LAB 2

## NAME: TEJASWI AYYADAPU
## CLASS ID: 2
## NAME: HIMA BINDU VATSAVAYI
## CLASS ID: 41
## NAME: APOORVA AVADHANULA
## CLASS ID:1

# 1.OBJECTIVE: 

We need to perform analysis on data set and apply the classification algorithms like Naïve Baye’s, SVM and KNN on the data set and observe which classifier gives the better result among all the algorithms.

## APPROACH:

First, we are replacing the null values with mean of their respective columns. Then we are dropping the attributes which are not required. Then we are dividing the data into training and test set. The we are fitting the above algorithms on the training and test data.

## CODE:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/1.JPG)

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/2.JPG)

## OUTPUT:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/out1.JPG)

## 2.OBJECTIVE:

We need to choose any dataset and apply k-means on the dataset and visualize the clusters on matplotlib. And we need to determine which k is best using elbow method and evaluate the silhouette score. 

## APPROACH: 

We took the car dataset. The k range is from 1 to 11 and determine which k is better using            elbow method. Elbow method can be used to plot number of clusters and mean value from which we get the optimal value. Then we determine the silhouette score. The silhouette value is a measure of how similar an object is to its own cluster (cohesion) compared to other clusters (separation). Then are doing the k means clustering then we are using matplotlib function to visualize the clusters.

## CODE:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/2-1.JPG)

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/2-2.JPG)


## OUTPUT:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/out2-1.JPG)

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/out2-2.JPG)

## 3.OBJECTIVE:

In this we need to take an input file and tokenize it and then apply lemmatization technique and find all the trigrams for the words and then find most commonly repeated trigrams and find the sentences which has these trigrams and concatenate them.

## APPROACH:

First, we are taking an input file. We are then tokenizing the words and then applying the lemmatization the words. After this, we are finding the trigrams for those words. After this we are finding the most repeated trigrams using mostfrequent function. Then we are extracting the sentences which have most repeated trigrams and then concatenating them and printing the concatenated result.

## CODE:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/3-1.JPG)

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/3-2.JPG)


## OUTPUT:
![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/out3.JPG)

## 4.OBJECTIVE: 
In this we need to create multiple regression by choosing a dataset and evaluate the model using RMSE and R2 and find the improvements if any before and after the EDA.

## APPROACH:
We took the wine quality dataset. First, we are doing the EDA ( Exploratory Data Analysis) and finding null values and removing the attributes which are not required for the target variable. Then we are encoding the categorical features. Then we are dividing the dataset into training and test data and then finding the RMS. This process is done before applying the EDA and also after applying the EDA. Then we are comparing the accuracy score. 

## CODE:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/4-1.JPG)

## OUTPUT:

![](https://github.com/Tejaswi789/Python_LAB2/blob/master/images/out4.JPG)
