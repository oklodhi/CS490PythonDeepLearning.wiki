## This is the WIKI for DL ICP 7 due July 9, 2020

## Tasks
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Questions.PNG)


## Question 1
Given below are the graph plots that show the relationship of loss vs accuracy of the training and testing data set. The general conclusion that can be drawn is that as the model trains for more epochs, the accuracy for both training and testing will increase as loss decreases. This can be interpreted as the model getting better and better at learning. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_DL_2/ICP2_DL.ipynb)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question1.PNG)


## Question 2
We were supposed to validate whether the model was making the correct predictions based on the pictured number. Here, just taking a random image from the data set, we get the number 0. When this was passed through the prediction model, it also correctly  predicted 0, which can be seen at the end of the code. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_DL_2/ICP2_DL.ipynb)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question2.PNG)


## Question 3
For this task, I added a few new layers and ran the model on tanh activation which gave a slightly less accuracy than the relu activation. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_DL_2/ICP2_DL.ipynb)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question3_1.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question3_2.PNG)

As compared to the accuracy of the relu
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question3_3.PNG)


## Question 4
This question asked to eliminate the scaling and compare the accuracy of the non-scaled data. All we had to do was comment out the following 3 lines of code. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_DL_2/ICP2_DL.ipynb)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question4_1.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question4_2.PNG)

As compared to the accuracy of the scaled models
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_2/Question3_3.PNG)

