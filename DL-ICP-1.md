## This is the WIKI for DL ICP 7 due July 2, 2020

## Question 1
The goal of this question was to modify the given deep learning model code, and add another dense hidden layer to see how much the accuracy changes. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_DL_1/ICP1_DL_Question1.ipynb)
 

Here is the result of the base model. 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/1_basic_result.PNG)

Adding an additional hidden dense layer ![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/1_dense_model.PNG)


We get the model accuracy of ![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/1_dense_result.PNG)



## Question 2-3
This question asked to repeat question 1, but with the Breast Cancer dataset. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_DL_1/ICP1_DL_Question2.ipynb)

The resulting basic accuracy is
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/2_basic_result.PNG)

Adding a dense layer to this model gives accuracy of
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/2_dense_result.PNG)

Here is the addition of question 3, which asked to normalize the data before feeding to the model. 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/2_standardScaler.PNG)

And re-running the entire model with this new normalization results in the following
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_DL_1/2_standardScaler_result.PNG)