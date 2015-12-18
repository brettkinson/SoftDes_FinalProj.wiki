#Machine Learning

![Random Forest Regression Diagram](https://github.com/brettkinson/SoftDes_FinalProj/blob/master/RFDiagram.png)

###How do Random Forests work?   
Random Forests work by creating a "forest" of randomized decision trees, each which can take the given training data learn  
an outcome based on that.  They actually can perform both classification and regression.  The decision trees can be   
specified in number, as well as depth, but this functionality is unnecessary for our project.  Random forests actually   
select sub samples of the data set to work on, and use averaging to minimize error and over-fitting.   
Random forests take in a set of training data and training results and are fit to that data and results.  After they are   
trained, they can be used on a test set of data, regardless of whether the results are known.  It is important to make   
sure that the test set is separate from the training set, because the model will already know the predictions of the   
training set.  

###How are we using Random Forests   
We are using a Random Forest Regressor to predict the polling outcomes of presidential debates.  This means that we give   
the random forest a set of numeric data that we generated from the debates, as well as poll data that corresponds to the   
time when the debates happened.  

###How are we presenting our results   
Our results are presented very simply.  Once the algorithm has learned, it is given a test set and predicts the outcome   
which is then printed, along with the test accuracy, (if the resulting polling data from the given test debate is known.)   
The program also displays a table of coefficients that correspond to the relative weight of each variable in the prediction.  