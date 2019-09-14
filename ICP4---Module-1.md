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

  
The entire code for the tasks below can be found [here](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/tree/master/Source%20Code/ICP4)

Task 1:  Find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

Code:![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/CorrelationTask1.PNG)

Output: ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%204/CorrTask1%20Output.PNG)

Explaination: We have use Pearsons Correlation and P-value to measure the correlation between the feature column 'Sex' and target column 'Survived'. 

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

Answer: Since the Pearsons Correlation between 'Sex' and 'Survived' gave a numeric value of 0.54, it is in between 0 and 1, 1 being too strong impact over 'Y' and 0 being no impact, therefore a value of 0.54 does not justify a strong impact over target variable 'Y' here being 'Survived', also the p-value converted to a whole number is 1 which is much more grater than 0.1, means that the feature is not a strong indicator for 'Y'. Therefore, column 'Sex' can be discarded.







