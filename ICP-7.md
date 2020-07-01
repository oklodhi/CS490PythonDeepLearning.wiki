## This is the WIKI for ICP 7 due June 30, 2020

## Question 1 Part A-B
The goal of this question was to change the given classifier code and apply SVM model to analyze the change in accuracy.

Part B made us change the TF-IDF vectorizer to use bigram and again, analyze the change in accuracy. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_7/ICP7_Question1.ipynb) \

The accuracy changes can be noted as follows: (basic classifier, SVM, bigram IF-IDF, SVM + bigram TF-IDF) 77.4% > 83.5% > 76.5% > 83.9% approx. 

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_7/1.PNG)


## Question 1 Part C
The goal of this question was to repeat the steps in Question 1, part A and B, while adding the argument stop_words='english', and comparing the overall accuracy changes. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_7/ICP7_Question1c.ipynb)

The accuracy changes can be noted as follows: (basic classifier, SVM, bigram IF-IDF, SVM + bigram TF-IDF) 81.7% > 83.5% > 80.7% > 84% approx. 

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_7/2.PNG)


## Question 2-4
The goal for these questions was to apply NLP techniques. After using Beautiful Soup to web scrape data, several techniques were applied. Including: tokenization, POS, stemming, lemmatization, trigram, and named entity recognition. [Code (https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_7/ICP7_Question2to4.ipynb)

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_7/3.PNG)