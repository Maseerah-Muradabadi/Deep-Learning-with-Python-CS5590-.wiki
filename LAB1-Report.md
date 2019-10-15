Name : Maseerah Muradabadi(Class ID: 23)


**LAB1 Submission – Deep Learning with Python CS5590 Module 1**

The source code files and all the input csv files are  [here](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/tree/master/Source%20Code/lab%20codes)

**Team Members: **
1.	Vamsi Draksharam (Class ID: 14) – Programs 1, 2 & 8

2.	Maseerah Muradabadi (Class ID: 23) – Programs 4, 5 & 6 [Video link](https://www.loom.com/share/c0e7d8e9235340e1b2666796fe8d9abb)

3.	Ahmed Siddiqui (Class ID: 30) – Programs 3 & 7 (only 2 because both these programs were lengthy and time consuming) [Video link](https://drive.google.com/file/d/1JtfV6JQbDBYquyiLDeW-1i3M4Bx9iYEZ/view)

**[Documentation: Written by every team member for their respective programs]**

**Question 1: Write a program to find a longest substring without repeating characters from a given string input from the console. **

**Sample Input: ‘ababcdxa’ **

**Sample Output: abcdx.**

Objective: Finding longest substring containing no repetitions

Features: Sample input and output are used to verify the program 

Code Steps:


Step 1: There is a method and a main function that controls the program flow, in main we take user’s input and return the longest substring

Step 2: In method longest_substring, we are using a dictionary to store the letters that were input, we check if the word  is present in the dictionary or not, if it is present then skip it and don’t add it to the dict, lastly print all dict contents

Step 3: Program goes to the main function for the execution
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/1/Screenshot%20(257).png)

Output: Sample input is provided
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/1/Screenshot%20(258).png)
 
Configurations: No configurations needed

Limitations: No limitations

References: No references needed

**Question 2: Suppose you have a list of tuples as follows:[( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))]**


**Create a dictionary with keys as names and values as list of (subjects, marks) in sorted order.{John : [(‘Physics’, 80), (‘Science’, 95)]Daniel : [ (’History’, 75), (‘Science’, 90)]Mark : [ (‘Maths’, 100), (‘Social’, 95)]}**

Objective: Tuple to Dictionary conversion

Features: A tuple is immutable, and dictionary have key: value pairs

Code Steps:

Step 1: We are using two methods: one to convert tuple to dict and another to sort the dict contents

Step 2: In the method to tuple to dict, we loop through the two unique contents m, n in a tuple, we add m to the dict and an empty list[] and then append the items in n inside this empty list, for each item

Step 3: In method sorting, if the value of an item is first in a tuple then we sort the dict in a wy where it follows that the same item is first even in the dict

Step 4: We assign the tuple with values, create an empty dict and call the tuple to dict method and print the converted  values in dict

 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/2/Screenshot%20(261).png)

Output: The dictionary does follow key: value convention, with student name as key and course and marks as a list of values
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/2/Screenshot%20(262).png)

Configurations: No configurations needed

Limitations: No limitations

References: 
1.	Class slides and programs 


**Question 3: Write  a  python  program  to  create  any  one  of  the  following  management systems.**

 **1.   Airline   Booking   Reservation   System  (e.g.   classes   Flight,   Person, Employee,   Passenger etc.)**

**2. Library Management System (eg: Student, Book, Faculty, Department etc.).**

Objective: Airline Booking Reservation System, An application that registers customer flights from source stop to destination stop

Features:  It contains some useful classes like Person, Flight, Employee, Passenger, Pilot.
We are assigning the values to each class entity and executing the main function

Code Steps:

Step 1: Create a class Person and define method init that saves person’s name, age, sex and person count

Step 2: Create a class Flight and save flight info like airline code, from location, to location and the date

Step 3: Create a child class employee whose parent is person, and save info like name, age, sex and id

Step 4: Create a child class passenger whose parent is person and save info same as person class

Step 5: Create child class Pilot with multiple inheritance having parent classes person and flight and use the same info as the parent class

Step 6: In main function assign values to all the classes created and call every class to get the output
  
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/3/Screenshot%20(275).png)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/3/Screenshot%20(276).png)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/3/Screenshot%20(277).png)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/3/Screenshot%20(279).png)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/3/Screenshot%20(280).png)

Output: Displays all the persons info and passenger details and flight detail

 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/3/output.PNG)

Configurations: No configurations needed

Limitations: No limitations

References:
1.	Class slides and programs


**Question 4:  Go  to https://scikit-learn.org/stable/modules/clustering.html#clustering and fetch comparison of the clustering algorithms in scikit-learn.**

**Hint: Use BeautifulSoup package.**

Objective: Web scrape contents from a clustering table present on the given website

Features: The table on the given webpage looks like the one given below, it is a table describing clustering methods 
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/4/clustering%20table.PNG)
Code Steps:

Step 1: Import request and BeautifulSoup library

Step 2: Save the webpage address in a variable and using urllib.requests function open that URL

Step 3: We need to parse the contents of the website and save it to a variable, this variable will be used for finding further tables or div or class or a tags of the webpage

Step 4: Since we need to access contents of a table, we will first find all the tables and then find all the table rows inside the tables

Step 5: Using a lost comprehension, we will loop through the table rows to find the table data ‘td’, and fetch all the texts using i.text in td and print the contents 
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/4/code%20ques%204.PNG)

Output: Prints all the text from the clustering table 
 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/4/output%204.PNG)

Configuration: Make sure that the webpage allows webscraping or else you will end up with null values as output

Limitations: No limitations

References:
1.	https://www.edureka.co/blog/web-scraping-with-python/



**Question 5: Pick  any  dataset  from  the  dataset  sheet  in  the  class  sheet  or  online  which includes both numeric and non-numeric features a. Perform exploratory data analysis on the data set (like Handling null values, removing  the  features  not  correlated  to  the  target  class,  encoding  the categorical features, ...) **

**b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.**

Objective: Perform EDA and fit classification algorithms like Naïve Bayes, KNN and SVM 

Features:  We are using the titanic.csv ass our data set, our target is ‘Survived’ and we have features like PassengerId, Name, Age, Sex etc. 

Code Steps:

Step 1: Import libraries that are needed

Step 2: Read the data 

Step 3: Sum up al the null values from all columns and print it

Step 4: Drop all null values

Step 5: Since columns Embarked, Cabin and Age have null values we can manipulate Embarked and Age by filling missing values with a mean value and drop Cabin column

Step 6: Find the most and least correlated features to target ‘Survived’ and drop the least correlated.

Step 7: For column Sex convert categorical row values male and female to numeric int values 0 and 1

Step 8: Fit models naïve bayes, knn and svm by calling the model and then fitting it on traing data and predicted the model on testing data and finally calculating the accuracy using metrics.accuracy_score()


 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/5/code%20ques%205%20part%201.1.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/5/code%20ques%205%20part%201.2.PNG)
 
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/5/code%20ques%205%20part%202.PNG)


Output:
Showing the null sum count from each column
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/5/output%20ques%205%20part%201.1.PNG)
 
Values before and after conversion:
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/5/output%20quest%205%20part%201.2.PNG)
SVM outperformed NB and KNN
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/5/output%20ques%205%20part%202.PNG)
Configurations: Check data set after each step

Limitations: No limitations

References:

1. Class slides

2. In class programming code


**Question 6: Choose  any  dataset  of  your  choice.  Apply  K-means  on  the  dataset  and visualize the clusters using matplotlib or seaborn.**

**a. Report which K is the best using the elbow method.**

**b.  Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class)**

Solution:

Objective: To clean the data, perform K means clustering and visualize it

Features:
Let us understand the ‘CC.csv’ data set that was given in class lesson 6 for clustering problem
In the data we see 17 rows that are customer id, balance, purchases, installments purchases, cash advance, credit limit, purchase transactions etc
These columns are contributing some knowledge about the target ‘tenure’
Tenure generally has many meanings but according to this data given it means ‘reverse mortgage’
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/dataset.PNG)
Explaining our data: 
Say an old customer of age 62 has a property of x dollars, now he will apply for a monthly loan by keeping his property in the bank. More technically: a reverse mortgage is a loan. A homeowner who is 62 or older and has considerable home equity can borrow against the value of their home and receive funds as a lump sum, fixed monthly payment or line of credit. Unlike a forward mortgage—the type used to buy a home—a reverse mortgage doesn’t require the homeowner to make any loan payments.

Code Steps:

Step 1: Import the needed libraries

Step 2: Read the data from csv file

Step 3: Using index by row function we take data into x_train variable

Step 4: EDA – Count null values from all columns and print their sum

Step 5: Drop all rows that have null values

Step 6: Find the most and least correlated features to target ‘Tenure’ and drop the least correlated.

Step 7: Do feature scaling so that all features are in the same range and larger value features don’t dominate the rest using StandardScaler() and transform our data into a dataframe that is feature vectored already

Step 8: Using list comprehension, loop through the the number of K clusters and calculate the Silhoutte Score, print them and plot the elbow method that shows the optimal k value

Step 9: using seaborn libraries use the top 4 correlated features and plot two graphs to get insights on the data. Pick the one that defines the clusters clearly and analyze it

 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/code%20part%201.PNG)
 
 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/code%20part%202.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/code%20part%203.PNG)

Output:  

 ![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/output%201.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/output%202.PNG)

 The optimal number of clusters is k=8
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/output%203.png)



![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/output%204.png)
The above plot does not separate the data properly giving any meaning information about tenure


![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/6/output%205.png)
The graph above clearly shows the reasons when tenure can be approved for customer xyz

Findings:
Now based on our data set we found in the EDA part that features like credit limit, purchase transactions and so on contribute a lot towards grouping or basically understanding the data spread


Decision:
The first seaborn plot contributing to our target ‘Tenure’ is a scatter plot of ‘Credit Limit’ vs ‘Purchase Transactions’, these features are also the most correlated, we can observe that to achieve a tenure of 12 the data clusters between ‘$0 -$1500’ of credit limit the most but only if the purchase transactions are less than a 100. 
On point: That just says that if we have a customer looking for tenure payment plan then he must show a valid bank account with credit limit of anywhere from $0 to $1500 and his purchase transactions should be less than 100.

 
Configurations: Install Anaconda and the libraries needed, analyze your data thoroughly

Limitations: No limitations were found

References:

1. https://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_silhouette_analysis.html

2. https://www.investopedia.com/mortgage/reverse-mortgage/

**Question 7 : Write a program in which take an Input file, use the simple approach below to summarize a text file:Link to input file: https://umkc.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrw**

a. Read the data from a file

b. Tokenize the text into words and apply lemmatization technique on each word.

c. Find all the trigrams for the words.

d. Extract the top 10 of the most repeated trigrams based on their count.

e. Go through the text in the file

f. Find all the sentences with the most repeated tri-grams

g. Extract those sentences and concatenate

h. Print the concatenated result

Objective: Traditional preprocessing techniques carried out in a NLP program

Features:  The input file is a simple text file with a lot words

Tokenization means to split all the words

Lemmatization means to find out the root base vocab word of the input word( Ex: if teeth is given then return tooth)

Trigrams means the words are split in a group of 3 words

Code Steps:

Step 1: Import the webscraping libraries and scrape the text from the url

Step 2: Open a new file and write the text contents that were previously fetched into it

Step 3: Import all required nltk libraries

Step 4: Now read the file that was written into a new file in step 2

Step 5: Carry out word tokenization, lematizations and trigrams for the text in the file

Step 6: For lemmatization we used an empty list and  looped through each word in the file and added it to the empty list

Step 7: For finding trigrams we loop through n grams with a limit 3 per ngram and append the trigrams to an empty list and print them

Step 8: Using most_common() function we fetch the most common trigrams and top 10 most common trigrams as well

Step 9: Carry out sentence tokenization, create an empty list to store the concatenated sentences, loop though the 
trigrams and fetch most repeated sentences and append them to the list. If the trigram are present in the top 10 trigrams then add them to the list

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Code7.1.PNG)
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Code7.2.PNG)
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Code7.3.PNG)

Output:
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.1.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.2.PNG)
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.3.PNG)
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.4.PNG)
 
 
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.5.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.6.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.7.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/7/Output7.8.PNG)

Configurations: import libraries correctly and also looping must be done right

Limitations: No limitations

References: 

1. Class slides

2. In class programming code

**Question 8: Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class).**

 **Evaluate the model using RMSE  and  R2  and  also  report  if  you  saw  any  improvement before and after the EDA.**

Objective: Perform multiple regression and calculate the rmse and r^2, next perform EDA and calculate the same
Features: We are using the food sales data that contains info about the sales for certain foods along with state tax, no of meals, bus persons, productivity rate etc

Code Steps:

Step 1: Read the data from the csv file

Step 2: Check the skewness of the training data, there is no skewness in data

Step 3: Check the most correlated features

Step 4: Handle the null values by printing the sum of nulls in all columns and drop the null values

Step 5: Take log transform of the data and fit the multiple regression model on the training data and predict the model on testing data and check the accuracy score using rmse and r^2 metrics

Step 6: Plot the graph for predicted sales and actual food sales, plot a heatmap of all the features and their correlations using seaborn library
   
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/8/Screenshot%20(270).png)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/8/Screenshot%20(271).png)


Output:

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/8/Screenshot%20(272).png) 

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/8/Screenshot%20(273).png)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/lab1/8/Screenshot%20(274).png)

Configurations:

Limitations: No limitations


References:

1. Class slides

2. In class programming code

