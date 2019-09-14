**Name: Maseerah Muradabadi               Class ID: 23**

**ICP 4 - Module 1 - Machine Learning - Classification: Naive Bayes, SVM, KNN with Scikit Learn**

**Introduction:**
In this class we have learned the working and implementation of a few classifiers like Naive Bayes, K-nearest neighbour, Support Vector Machines with two kernels- linear and radial bias function(rbf). We have also learned to find our correlation between any feature and the target variable using Pearsons Correlation and P-value method.

**Installations:**

1. Python 3.7.4
2. PyCharm IDE
3. Anaconda package

**Libraries used with statements:**
1. Pandas
2. Scipy
3. Sklearn (Sci-kit Learn): 
   i) cross_val_score
  ii) GaussianNB
 iii) train_test_split
  iv) metrics
   v) SVC

  
The entire code for the tasks below and their corresponding data file in csv can be found [here](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/tree/master/Source%20Code/ICP4)

**Task 1:**  Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

**Code:**![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/CorrelationTask1.PNG)

**Output:** ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/CorrTask1%20Output.PNG)

**Explaination:** We have use Pearsons Correlation and P-value to measure the correlation between the feature column 'Sex' and target column 'Survived'. 

Correlation: a measure of the extent of interdependence between variables. 

Let us first define Pearsons Correlation: 

The Pearson Correlation measures the linear dependence between two variables X and Y.
The resulting coefficient is a value between -1 and 1 inclusive, where:

1: Total positive linear correlation. 

0: No linear correlation, the two variables most likely do not affect each other. 

-1: Total negative linear correlation.

Let us define a P-vale:

The P-value is the probability value that the correlation between these two variables is statistically significant. Normally, we choose a significance level of 0.05, which means that we are 95% confident that the correlation between the variables is significant.

By convention, when the
1. p-value is $<$ 0.001: we say there is strong evidence that the correlation is significant. 

2. the p-value is $<$ 0.05: there is moderate evidence that the correlation is significant. 

3. the p-value is $<$ 0.1: there is weak evidence that the correlation is significant. 

4. the p-value is $>$ 0.1: there is no evidence that the correlation is significant.

**Answer:** Since the Pearsons Correlation between 'Sex' and 'Survived' gave a numeric value of 0.54, it is in between 0 and 1, 1 being too strong impact over 'Y' and 0 being no impact, therefore a value of 0.54 does not justify a strong impact over target variable 'Y' here being 'Survived', also the p-value converted to a whole number is 1 which is much more grater than 0.1, means that the feature is not a strong indicator for 'Y'. Therefore, column 'Sex' can be discarded.


**Task 2:**  Implement Naïve Bayes method using scikit-learn library
Use dataset 'glass.csv' to  train_test_split to create training and testing part
Evaluate the model on testing part using score and classification_report(y_true, y_pred)

**Code:** ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/NaiveBayesTask2.PNG)

**Output:**![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/NaiveTask2%20Output.PNG)

**Explaination:** Naive Bayes classifier's accuracy on the dataset 'glass.csv' is 46% which shows that this algorithm is a poor fit for the data distribution of this dataset

**Task 3:** Implement linear SVM method using scikit library Use the same dataset above Use train_test_split to create training and testing part Evaluate the model on testing part using score and classification_report(y_true, y_pred)Which algorithm you got better accuracy? Can you justify why?

**Code:** ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/linearSVMTask3.PNG)

**Output:** ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/linearSVM%20output.PNG)

**Explaination:** The Support Vector Classifier's accuracy is 77.18% which outperformed Naive Bayes performance on test set. Thus SVC is better than Naive bayes for this dataset

**Task 4:** Implement the SVC for the kernel 'rbf' and compare it with the linear SVC

**Code:** ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/rbfSVMTask4.PNG)

**Output:**![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/rbfSVM%20output.PNG)

**Explaination:** The SVC using radial bias function kernel did not increase our performance in terms of accuracy when compared with the linear SVC. Usually the rbf SVC has a better accuracy than linear SVC. But since our rbf algorithm did not improve our accuracy we can say that our data is linearly separated and does not require higher dimensions to separate it.

**Configurations: **

Before using any libraries, install them via project interpreter while having Anaconda installed. 

**Limitations:**

There were no limitations while implementing the above algorithms

**References:**

1. https://courses.cognitiveclass.ai/courses/course-v1:CognitiveClass+DA0101EN+2017/courseware/fc41b62468384868b55beccc491d22c7/



