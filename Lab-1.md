<h1>Lab Assignment-1</h1>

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

## Objective:

This Lab work is divided into 6 parts, to get familiar with python and Machine learning and understand the basic topics. Few of the topics covered in this lab are:

* Loop structures, Conditional statements, Functions, Tuples.
* Complex data types, Dictionary, Sets, Python Functions, Web Scraping.
* Classes, Object-Oriented Concepts, Inheritance, instances, Scientific packages.
* Data types, Operators, Conditional Statements.
* Introduction to Machine Learning, terminology in Machine Learning, Regression, Clustering, Classification, Evaluating model.

## Source Code : [Source Code](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/tree/master/Lab-1/Source)

## Video Link : 

### Part1: [https://www.youtube.com/watch?v=_-fJOc4tkVM](Video)

### Part2: [https://www.youtube.com/watch?v=JQSmQFPxxZM](Video)


## Question-1

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question1-1.png)

We created a list named list1 with our input values and created an empty dictionary. If the name of the person was not a key in the dictionary, I created a new person and an empty list. I then appended to that tuple. If the name is already in the list then I simply added the class and grade to that key.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question1-2.png)

The final step was to print the dictionary in the sorted order: 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question1-3.png)
 
## Question-2
 
![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question2.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question2-1.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question2-2.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question2-3.png)

The Basic idea of the solution is like to determine if a string has all unique characters, and count them to the list.

## Question-3

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-1.png)

## Library Management System
Now, we have created the basic required classes class 1 and class 2 named department and book.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-2.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-3.png)

In person class, we created functions for check out books and return books. We created a private variable named __num_persons. The book list of person class of our code includes checked out as an element, it tracks the id of the person who took it. By this way, we can know the current holder of the book and what books are checked out under a person.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-4.png)

Here we used the owner variable to prevent double checkout. If this variable is zero it indicates that no person is holding the book and if it is not 0 we can understand that the book was checked out. 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-5.png)

**Test Output: **
In order to test, I created multiple instances of the classes that were used for testing.


![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-6.png)

By observing the below results, we can say that the objects were created correctly.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-7.png)

Then, I used the classes to check out some books:

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-8.png)

Notice that faculty_2 and Student_1 are both trying to check out book_1. This should prevent student 1 from obtaining the book because the faculty already has it. Notice that we get a log of an error “book already checked out”

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-9.png)

Student 1 was successful in getting book 2 and 3 and that Faculty 1 was able to get book_1.
We tested the return functionality:
Student_1.return_book(book_2)
After running this code could see that the book was successfully returned 


![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-10.png)

Student 1 no longer had book_2 but still had book_3

## Airline Reservation System

We created 5 classes named Flight, Person, Flights, Passenger, Pilot. 

**Class1:** Person class includes Passenger, Flight booking agent, Pilot.  

**Class2:** Flights class to display flights in the airport

**Class3:** Passenger class includes passenger name and Passport number

**Class4:** Pilot class does multiple inherit both person and passenger classes

**Class5:** Flight class inherits pilot

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-11.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-12.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-13.png)
 
We designed using the classes and constructors. The code consists of five classes. 
The init constructor in all the classes are defined. 
Inheritance was implemented. 
Super call of method is done. 
Self has been written throughout the question.
 One private data member in the code has been written. 
Multiple inheritance and relationship between the classes have been shown. 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question3-14.png)
 
The details of the agent, Flight and the other details as per the classes has been displayed. The airport name and the details of the number of departure and arrival flights are also displayed as per the user.

## Question-4

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-1.png)

Split the dataset to the training set and test set

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-2.png)

Evaluate the model using R2 and RMSE Without EDA

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-3.png)

R2 and RMSE Without EDA will give an error as there are some non-numeric values and also nan values which are not converted as scores can only be defined when they represented in numerical

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-4.png)

**Performing EDA:**
dataset.info()

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-5.png)

In this dataset, there is no NULL value. We don’t need to convert any data into numeric.
We wrote code to sort the columns i.e., features that are most positively correlated and the features that are negatively correlated with the target.

**Finding Correlation for better Scores and Good Model:**

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-6.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-7.png)

From this result, the feature __year_resale_value ,  power_per_factor ,Horserpoer Engine_size  should be considered because they have score more than 0.6 and Top 4 Correlated

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-8.png)

**Without EDA:** Error

**With EDA: **

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question4-9.png)

**Question-5**

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question5.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question5-1.png)
 

If We go to the link mentioned above, we can find the attribute information as follows:
Pregnancies, 
Glucose,
BloodPressure,
SkinThickness,
Insulin,
BMI,
DiabetesPedigreeFunction,
Age,
Target: Outcome
 
We have six features namely: **Glucose, Blood Pressure, Insulin, Age, BMI, Diabetes Pedigree Function**

**a. Perform EDA **

In order to know how many null values present in the dataset, we use these few lines of code 

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question5-2.png)

The output for the above code will be:

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question5-3.png)

So, from the output we can say that there are no NULL values in the dataset.

Now, we have to convert the non-numeric features into numeric features by including this piece of code.

By doing this all the non-numeric data will be converted to numeric data. After this we have delete the columns i.e, features which are not corelated to TARGET. For doing this we have to find the correlation of Target with each column.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question5-4.png)

We can see clearly that KNN got high accuracy when compared to GNB.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question5-5.png)

**Question-6**

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6-1.jpg)

By implementing the above code we can determine the Kmeans is 3.

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6-2.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6-3.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6-4.png)

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6-5.png)

**b. Silhouette Score**

![](https://github.com/VidyullathaKaza/CS5590-Python_DeepLearning_Labs/blob/master/Lab-1/Documentation/Screenshots/Question6-6.png)
