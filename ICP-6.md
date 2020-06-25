## This is the WIKI for ICP 6 due June 25, 2020

## Question 1
The goal of this ICP was to learn how to use K Mean clustering with the Elbow method to predict and analyze data. [Code](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/ICP_6/ICP6.ipynb)

To start off, I read the file into the code, and took care of all the null values in the data. There were 2 ways I could have went about solving the null values. I could have either dropped them completely or fill them with placeholder values. I decided to fill the nulls with the mean value instead of dropping them. 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_6/1.PNG)


After that I fit the data into a K means model and plot the graph, and predict the score. I decided to go with a cluster of size = 2.
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_6/2.PNG)


And using that size = 2 cluster, here is the equivalent scatter plot for the data. 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_6/3.PNG)


After that, below is the re-scaling and applying PCA. I redrew the graph of the K means shapes, and the final scatter plot. The difference in score was very minimal. 0.74029 -> 0.74030
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/ICP_6/4.PNG)