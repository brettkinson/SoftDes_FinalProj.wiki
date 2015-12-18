#Design Refinement

###Updates   
There were a few updates to go with the initial work process and design review:  
First, we decided on five variables to take from the debate transcript data: Word Count, Number of times the candidate is mentioned, Accessory count, (this counts audience reactions such as laughter and applause, which are denoted in some of the transcripts,) Sentiment Analysis, and finally Political Analysis.  Another update was our deciding on a machine learning algorithm to use, namely the Random Forest Regressor.  This algorithm is extremely versatile, is used to predict numerical data, and has the ability to determine the relative weights of the features of the data.
We also combined the disparate functions we had been creating into methods of classes, creating a more object-oriented structure. This resulted in two classes, Transcript and Debater, which can be seen below. This made code testing far more cohesive and understandable, and improved our organization.

![UML Diagram](https://github.com/brettkinson/SoftDes_FinalProj/blob/master/img/UMLDiagram.png)

###Additions   
We made one major addition as a result of this initial design phase, and this was in our ability to differentiate candidates from moderators. Simple counting and comparing proportions of question marks to periods had not worked as planned, and so we created a system which compared standard deviations of both words spoken, and average word length, to determine each participant's role.We also trimmed down some of the extra features we were trying to include, namely financial data and data pulled from twitter, to better scope our project for the time that we had available.  