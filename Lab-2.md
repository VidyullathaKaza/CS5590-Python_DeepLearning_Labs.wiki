<h1>Lab Assignment-2</h1>

<h4>Team Details
Lab Id: 4</h4>
<blockquote>
 <p><strong>Name: </strong> Bala Vignan Reddy Kandula</p>
 <p><strong>Email Id: </strong>bkr62@mail.umkc.edu</p>
<p><strong>Class Id: </strong>9</p>
 </blockquote>
<blockquote>
 <p><strong>Name: </strong>Vidyullatha Lakshmi Kaza</p>
 <p><strong>Email Id: </strong>vkrwc@mail.umkc.edu</p>
 <p><strong>Class Id: </strong>13</p>
</blockquote>
<blockquote>
 <p><strong>Name: </strong>Vikas Narravula</p>
 <p><strong>Email Id: </strong>vnzf8@mail.umkc.edu</p>
<p><strong>Class Id: </strong>27</p>
 </blockquote>


## Objective
Linear regression uses the general linear equationY=b0+b1*X where Y is a continuous dependent variable(for example predicting the prices of houses). Logistic regression is another generalized linear model procedure using the same basic formula, but instead of the continuously, it is regressing for the probability of a categorical outcome (for example predicting Email as spam or NOT spam. Also, another example can be using MNIST dataset in which the labels of the dataset are 10 different categories. So, the problem will be predicting the correct category of the input dataset). To apply CNN, LSTM and RNN models on text and image datasets for Text and Image Classification.

## Features
* Implement the Linear Regression.
* Implement Logistic Regression.
* Show the graph in TensorBoard.
* Report the accuracy changes, by changing the hyper-parameter.
* Understanding the difference between Linear Regression and Logistic Regression.


## Steps:

### Task-1:

Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class
a. Show the graph in TensorBoard

b. Plot the loss and then change the below parameter and report your view how the result changes in each case

a.learning rate

b.batch size

c.optimizer

d.activation function

### Objective:
The objective for the first problem is to analyse the Linear Regression Model on any Sample given Dataset.

Show the graph in TensorBoard Plot the loss and then change the below parameter and report your view how the result changes in each case a.learning rate b.batch size c.optimizer d.activation function

### Approach:
In order to implement the Linear Regression model, we have to take Abalone Dataset from UCI Data Repository. Using this dataset we can predict the age of abalone from the physical measurement. We have used the various Deep Learning libraries and packages like Keras, Tensorboard, optimizer and Activation functions to evaluate the model.

More details are given in the workflow section.

Dataset used
Dataset can be found here

Code:
The source code can be found here

Output/ Workflow:
A. Loaded the dataset and creating the Panda dataframe. 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w1.png)

B.Created the Age Column in abalone_data panda dataframe. 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w2.png)

C. Feature Statistic on given dataset 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w3.png)

As we can see all the Features are Numeric except Sex. No Missing Data present.

D. Creating X,Y train and validation dataframe. 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w4.png)

E. Normalizing the train and validation dataframe.
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w5.png)

F. Model Definition 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w6.png)

G. Defining the Number Epoch , batch size and defining tensorboard logic for graph. 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w7.png)

H. Fit the Model and calculating the Train and validation score . 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w8.png)

I.At the last we have plotted the loss graph 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w9.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/w10.png)

### Evaluation:
In order to evaluate the we run our programme ate get the train loss statistics. As we can see below for RMSprop optimizer, epoch=800 and batch size=128 and learning rate of 0.004 we got the minimum train loss. 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/eval1.png)

Similarly changed the optimizer ,batch size activation function and learning rate and evaluated the train loss as shown below. 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/al2.png)

Tensorboard Graph:

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/tensorGraph.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/o1.png)

Conclusion:
Using the evaluation above we can see that the RMSprop gives the better training loss as compared to Adam optimizer and also Epoch and learning rate playes very significant role in same.


## Task-2:

Problem Statement:
Implement Logistic Regression with any data set of your choice.

a. Show the graph in TensorBoard

b. Show the Loss in TensorBoard

c. use score=model.evaluate(x_text, y_test)and then print(‘test accuracy’, score[1])to print the accuracy

d. Change three hyper-parameter and report how the accuracy changes

## Objective:

Linear regression uses the general linear equationY=b0+b1*X where Y is a continuous dependent variable(for example predicting the prices of houses). Logistic regression is another generalized linear model procedure using the same basic formula, but instead of the continuousY, it is regressing for the probability of a categorical outcome (for example predicting Email as spam or NOT spam.

## Dataset used

MNIST dataset is used for this problem, in which the labels of the dataset are 10 different categories.

## Code Snippet:

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/c2.1.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/c2.2.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/c2.3.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/c2.4.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/o1.png)

Parameter:
Part 1 of the problem:

batch_size = 128

nb_classes = 10

nb_epoch = 100

Optimizer='SGD'

Part 2 of the problem:

batch_size = 128

nb_classes = 10

nb_epoch = 100

Optimizer='RMSprop'

Part 3 of the problem:

batch_size = 50

nb_classes = 10

nb_epoch = 20

Optimizer='SGD'

Part 4 of the problem:

batch_size = 50

nb_classes = 10

nb_epoch = 100

Optimizer='SGD'

Conclusion:

part 1-
accuracy = 0.92 and loss = 0.28 (over test dataset)

part 2-
accuracy = 0.93 and loss = 0.3 (over test dataset)

part 3-
accuracy = 0.92 and loss = 0.3 (over test dataset)

part 4-
accuracy = 0.92 and loss = 0.27 (over test dataset)

Thus it is observed that we get slightly more accuracy when epoch is 100, optimizer is SGD, less batch size and nb class is 10 compared to others.

## Task-3

### Objective:

Implementing the Text Classification using the CNN Model on Spam text classification dataset.

### Approaches:

For Text Classification using CNN, we have used Spam text classification datasets. First of all, we have loaded data from files.

Split the processed data into train and test for our model.

Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task3.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task31.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task32.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task33.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/Task34.jpeg)

**Conclusion:**
We can see from below loss and Accuracy graph CNN performs very well on spam text classification datasets.

Conclusion: Accuracy is 86% and Loss is 28%

## Task-4

## Objective:

**Implementing the Text Classification using the LSTM Model on Spam text classification dataset.**

## Approaches:

Split the processed data into train and test for our model.

The setup the LSTM Model using Embedding. Add the LSTM layer with dropout 50%. Added the Dense of size 512 and activation used is relu, Dense of size 256 and activation used is tanh, Dense of size 2 and activation used is softmax. Compile model using Adam optimizer Perform Model fitting on train data and evaluated the model score and accuracy.

Also plotted the Loss and Accuracy on graph. The detailed explanation given below in workflow section.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task4.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task41.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task42.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task43.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/Task44.jpeg)

**Conclusion:**
We can see from below loss and Accuracy graph LSTM performs very well on spam text classification datasets.

**Loss:** 8% 
**Accuracy:** 98%

## Task-5

## Objective:
Comparing the LSTM and CNN Model Using the above models.

Observations:
* CNN has achieved good validation accuracy with high consistency, LSTM gave average performance but not consistent as CNN.
* LSTM model architecture is not for deployment in production.
* CNN outperformed LSTM in training time.

## Task-6

**Objective:**

To apply CNN Model on Image Dataset.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task6.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task61.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task62.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task63.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task64.PNG)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-2/Documentation/task65.PNG)

