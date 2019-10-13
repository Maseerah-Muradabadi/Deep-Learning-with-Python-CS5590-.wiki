**Name: Maseerah Muradabadi                            Class ID: 23**

**ICP 7 - Module 1 - Natural Language Processing using NLTK**

**Introduction:**

In this class we learned the basics of what is natural language processing, a few predefined word databases(like-wordnet, punkt, words) and also techniques to process these unstructured words while we receive them by using Tokenization(word and sentence) that splits the words or sentences, Stemming that splits the root word from suffix like 'ing', 'ies' etc, Lemmatization which returns the base vocabulary word of a given word like for geese it returns 'goose'.

After these above preprocessing techniques we fit the classification models on top of the training data, in the process, we transform the training data into a matrix that stores the list of documents as columns and list of words as rows and the values stored in each matrix is the frequency of the word appearing in that document. The next step it to go ahead and fit the model and calculate the accuracy



**Installations:**

1. Python 3.7.4
2. PyCharm IDE
3. Anaconda package

**Libraries used with statements:**

1. import requests
2. import bs4 from BeautifulSoup
3. import nltk
4. import sklearn

**Task 1.** Extract the following web URL text using BeautifulSoup
https://en.wikipedia.org/wiki/Google

**Task 2.** Save it in input.txt

**Code:** 

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%201%20and%202.PNG)

**Output: Input.txt**

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%201%20n%202%20input.txt)


**Task 3.** Apply the following on the text and show output:

a. Tokenization

b. POS

c. Stemming

d. Lemmatization 

e. Trigram

f. Named Entity Recognition

**Code:**
![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%203.1.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%203.2.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%203.3.PNG)

**Output:**

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%203.0.PNG)


![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%203.1.0.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%203.1.1.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%203.1.2.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%203.2.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%203.3.PNG)



**Task 4.** Change the classifier in the given code to

a.  KNeighborsClassifierand see how accuracy changes

b. change the tfidf vectorizer to use bigram and see how the accuracy changes    

TfidfVectorizer(ngram_range=(1,2))

c. Put argument stop_words='english'and see how accuracy changes

**Code:**

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%204%20a.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%204%20b.PNG)

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/code%20ques%204%20c.PNG)


**Output:**

![](https://github.com/Maseerah-Muradabadi/Deep-Learning-with-Python-CS5590-/blob/master/Documentation/ICP%207/output%204.PNG)

**Configurations:**

For question 4, the program was run on Goggle Collab since the there were errors when it ran on the machine due to low disk space

**Reference:**

1. https://github.com/wade12/WikiScraper/blob/master/

2. http://www.w3resource.com/python-exercises/

3. https://www.learnpython.org/
