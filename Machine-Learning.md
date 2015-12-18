#Machine Learning

![Random Forest Regression Diagram](https://github.com/brettkinson/SoftDes_FinalProj/blob/master/img/RFDiagram.png)

###How do Random Forests work?   
Random Forests work by creating a "forest" of randomized decision trees, each which can take the given training data learn an outcome based on that.  They actually can perform both classification and regression.  The decision trees can be specified in number, as well as depth, but this functionality is unnecessary for our project.  Random forests actually select sub samples of the data set to work on, and use averaging to minimize error and over-fitting.  Random forests take in a set of training data and training results and are fit to that data and results.  After they are trained, they can be used on a test set of data, regardless of whether the results are known.  It is important to make sure that the test set is separate from the training set, because the model will already know the predictions of the training set.  

###How are we using Random Forests   
We are using a Random Forest Regressor to predict the polling outcomes of presidential debates.  This means that we give the random forest a set of numeric data that we generated from the debates, as well as poll data that corresponds to the time when the debates happened.  This set of data, along with the corresponding polling data is given to the Random Forest  (RF) as a training set, which the RF uses to learn.  After the RF has learned, we can give it a test set to predict the out come of, which in our case is comprised of a new debate that was either not used to train the algorithm, or, for example, a debate that just happened, which has no corresponding poll data yet.  There is also the option of giving it poll data to go along with the test set, which can be used to see how well the algorithm performed on predicting the poll changes from the test set.   
   
**Code for Random Forest** (comments removed for fitting purposes)
   
    while training:		 
	i = i+1		

	model = RandomForestRegressor(n_jobs = 2)
	model.fit(X_train, y_train)

	prediction = model.predict(X_test)			
	trial_predictions[i-1] = prediction

	trialaccuracy = model.score(X_test,y_test)		 
	trial_accuracies[i-1]=trialaccuracy

	importances = model.feature_importances_
	indices = np.argsort(importances)[::-1]



	if i == num_trials:
		training = False 

###How are we presenting our results   
Our results are presented very simply.  Once the algorithm has learned, it is given a test set and predicts the outcome which is then printed, along with the test accuracy, (if the resulting polling data from the given test debate is known.) The program also displays a table of coefficients that correspond to the relative weight of each variable in the prediction.   
   

Example of Random Forest output (without sentiment analysis): 

    Test Accuracy:
    0.40925
    Test Predictions:
    [1.5599999999999998, -2.2600000000000002]
              Features  Estimated Importance
    0       word_count              0.538078
    1    mention_count              0.298091
    2  accessory_count              0.163831

