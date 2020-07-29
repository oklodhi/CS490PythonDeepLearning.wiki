# REPORT

## INTRODUCTION
This project was a group collaboration over Machine Learning modules in Python.

| Team Members |
| ------------ |
| Anh Nguyen |
| Daylan Quinn |
| Omer Khan |
| Anshit Saxena |
| Srichakradhar Nagireddy |

# Q5
### Video link: https://drive.google.com/file/d/1gSgVZsze2PFfjmp-WITWKrtRRp-HOEQD/view?usp=sharing

![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/1.PNG)

### Dataset
The dataset used for this model was the CIFAR-10 dataset which consists of 60000 images of size 32x32 pixels. These images are equally divided into 10 category labels which include: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. Of the 60000 total images, there are 50000 training images and 10000 test images. 

### Source codes
Source code for the autoencoder CNN can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_2/Q5/ProjectExam2_Question5_1.ipynb)

Source code for the PCA CNN can be found [here](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Source/Project_Exam_2/Q5/ProjectExam2_Question5_2.ipynb)

### Autoencoder CNN model
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/2.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/3.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/4.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/5.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/6.PNG)

### Autoencoder CNN prediction visualization
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/7.PNG)

### PCA CNN model
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/8.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/9.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/10.PNG)

### PCA CNN prediction visualization
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/11.PNG)

### Autoencoder accuracy and loss plots
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/autoencoderplots.PNG)

### Autoencoder CNN model accuracy and loss plots
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/autoencodercnnplots.PNG)

### PCA CNN model accuracy and loss plots
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/pcacnnplots.PNG)


### Autoencoder + CNN vs PCA + CNN 
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/autoencodercnnscore.PNG)
![](https://github.com/oklodhi/CS490PythonDeepLearning/blob/master/Documentation/Project_Exam_2/pcacnnscore.PNG)


As seen from the model accuracy and loss plots for both techniques and the final accuracy score for both, the PCA CNN resulted in a validation accuracy that was about 6% higher compared to the autoencoder cnn counterpart. This generally stays true regardless of how many times the models are and run and trained. The PCA CNN will generally do better. 
