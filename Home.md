## Name : Apoorva Geetanjali Avadhanula

##  Class Id:1

### Task-1: Implementing Naïve Bayes method using scikit-learn library

    In Naive Bayes classifier, We're using gaussian function as the underlying function. So, we're evaluating the model using the Gaussian function. The entire iris data is divided into training data and the test data. The training data is used to train the model and using the test data, we're evaluating the model. The data is divided into training and test data using the validation size. Here, in the code we're taking train and validation variables to do that. The training data is fit on the model using the GaussianNB() function and later validated. LAtr accuracy of the model is printed. The accuracu for the system is 90% in this case

### Source Code:

![](https://github.com/Apoorvag2597/Python-programming/blob/master/ICP4/wiki/bayescode.PNG) 

### Output:

![](https://github.com/Apoorvag2597/Python-programming/blob/master/ICP4/wiki/bayesoutput.PNG)

### Task-2: Implement linear SVM method using scikit library
    
    SVM is Support Vector Machine which is used for classification or regression problems. It uses kernel methods to transform the data. Here we're using same validation method to split the data into training and test data. We're importing LinearSVC() function to import the function. Using the training data, the model is fit and later output is predicted.

### Source Code:

![](https://github.com/Apoorvag2597/Python-programming/blob/master/ICP4/wiki/svmcode.PNG)

### Output:

![](https://github.com/Apoorvag2597/Python-programming/blob/master/ICP4/wiki/svmoutput.PNG)

### Task-3: Use the SVM with RBF kernel on the same dataset

     RBF is the Radial Basis Function, which is used for non-linear data. the Non-linear data is transformed using the linear function. The same function is used but here we're having a kernel as rbf where it changes. Here, we can see the system is 96% accurate.

### Source code:

![](https://github.com/Apoorvag2597/Python-programming/blob/master/ICP4/wiki/rbfcode.PNG) 

### Output:

![](https://github.com/Apoorvag2597/Python-programming/blob/master/ICP4/wiki/rbfoutput.PNG)


Using the Occam’s Razor principle, prefer the simplest solution to your problem. Linear SVM is much faster to train that a nonlinear (like the RBF kernel), so the performance can greatly improve. If your data has already lots of features, or you know that it’s linearly separable, most of the times there’s no reason to use non linear kernels.However, if you analyze the performance of the linear case and the cross validation error isn’t low as you wanted, try the non linear kernels. The kernel trick in SVMs just maps the features of your dataset to a higher dimension space where the data is linearly separable.The iris data is having lot of features so RBF kernel is having high accuracy

