**Name: Maseerah Muradabadi                  Class ID: 23**

**ICP 3 - Module 1 - Classes, Web Scraping and Numpy**

**Introduction:**

In this class we recalled some basic object oriented concepts and learned how they are used in python. Some of the topics that were covered are inheritance, instance of a class, classes and objects, constructors etc.
We also learned the importance of Web Scraping and implemented it on for a wikipedia page. Additionally, we used some Numpy functions on an array 

**Installations:**

1. Python 3.7.4
2. PyCharm IDE
3. Anaconda package

**Libraries used with statements:**

1. import requests
2. import bs4 from BeautifulSoup
3. import numpy as np

The entire source code for the below tasks in python can be found [here](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/tree/master/Source%20Code/ICP%203)

**Task 1:** Create a class Employee and then do the following

a. Create a data member to count the number of Employees

b. Create a constructor to initialize name, family, salary, department

c. Create a function to average salary

d. Create a Fulltime Employeeclass and it should inherit the properties of Employee classe. Create the instances of Fulltime Employeeclass and Employee class and call their member functions.

**Code:**
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/Employee%20task1.1.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/Employee%20task1.2.PNG)

**Output:**
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/Employee%20output.PNG)

**Task2:** Write a simple program that parse a Wiki page mentioned below and follow the instructions:

https://en.wikipedia.org/wiki/Deep_learning

a. Print out the title of the page

b. Find all the links in the page (‘a’ tag)

c. Iterate over each tag(above) then return the link using attribute "href" using get

**Code: **
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/WebScraping%20Task%202.PNG)

**Output:**
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/WebScraping%20output.PNG)

**Task 3:** Using NumPy create random vector of size 15 having only Integers in the range 1-20. 

Then reshape the array to 3 by 5

Then replace the max in each row by 0

(you can NOT implement it via for loop. You need to use np.where, reshape)

**Code:**
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/Numpy%20task%203.PNG)

**Output:**
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%203/Numpy%20output.PNG)

**Configurations:**

Before running the programs the above mentioned libraries had to be installed on Pycharm which already had Anaconda package. Since we had anaconda installed, installation of numpy, beautifulsoup4 and requests was easy from Settings -> Project Interpreter -> (+) -> Install Package

**Limitations:**

No limitations were found

**References:**

1. https://www.edureka.co/blog/web-scraping-with-python/
2. http://www.w3resource.com/pythonexercises/https://www.slideshare.net/milkers/beautiful-soup?qid=64c9989d-94f7-4811-b3102cd7cfcb272e&v=&b=&from_search=6
3. https://beautiful-soup-4.readthedocs.io/en/latest/



