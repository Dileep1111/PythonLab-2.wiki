# Python Lab Assignment – 2

Name – Dileep Kumar (Class ID – 7)
Name – Sireesha (class ID – 22)
Team – 8

1.	**Implementing a Model using Naive Bayes' classifier:**
**Introduction:** Naive Bayes' classification technique based on Bayes Theorem. It assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature. Linear Discriminant Analysis classifier is used to perform a supervised dimensionality reduction, by maximizing the space between the classes. 

**Objectives:** Get the data from by any source and form a prediction model using the algorithm Naive Bayes' so that we can make predictions from the data provided. Plotting the how many different kind of data we have using LDA and KNN

**Approach:** imported data from the sklearn datasets and form the train and test data which fits the data into the Naive Bayes model and plot the data points using the model and form a prediction model.

**Parameters:** Data is taken form the sklearn datasets and perform apply the Naive Bayes algorithm.

**Conclusion:** Applied the Naive Bayes and LDA algorithm on the Iris data and plotted the data points using the matplotlib and formed the classes of data with maximum distance so that we can predict using the data points and the class they belong to.

**ScreenShots:**
**Code**:
![NaiveBayes Code](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Naive%20Bayes%20Code.PNG?raw=true)

**Output:**
![fig2](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Naive%20Bayes%20Output.PNG?raw=true)
![fig3](https://github.com/SireeshaPandala/Python/blob/master/Lab%202/Documentation/Naive%20Bayes%20Graph.PNG?raw=true)

**2.	Implementing Support Vector Machine Classification Algorithm:**

**Introduction:** SVC is a classifier that is used to create a boundary between classes of data for the better and correct visualization of data.

**Objectives:** Get the data from by any source and split the data into 20% test and 80% training data and apply SVC with Linear kernel and SVC with RBF kernel and find the accuracies of the predicted values using both the methods.

**Approach:** Got the data from the sklearn datasets and assigned the categories. Assigned the data to train and test using the train test split so that the values are assigned to the train and test. Created two models SVC Linear Kernel and SVC RBF Kernel and fit the data into the models and calculated the predicted and found the accuracy score for both values which are calculated by two separate models.

**Parameters:** Data is taken form the sklearn datasets and perform apply the SVC algorithm.

Conclusion: Applied the SVC algorithm on the data that is being collected from the sklearn data sets and calculated the predicted values using the two models SVC linear kernel and SVC RBF kernel and calculated the accuracies for the both predicted values. Accuracy score is very accurate when used RBF kernel compared to the Linear kernel.
