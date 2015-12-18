##Reflection

####Analysis   
We succeeded in making our minimum viable product.  Our program successfully grabs debate transcripts from the internet, parses them, outputs variable data, and runs test and training data from the set of variable data through a Random Forest to predict the polling changes after a debate.  It works, fully, though there are still some things to discuss in terms of functionality.  The random forest predictions are not that good.  This is primarily a result of the fact that the training set is very small, (_very_ small), leading to inaccurate predictions.  The more data there is to learn from, the better the prediction will be.  It seems like this project as it is now was well scoped for the time that we had to work on it, though there are definite improvements that could be made with more time.  

####Design
The best design decision that we made was to create modularity by way of classes, which allowed seamless incorporation of the sentiment analysis code with the debate parsing structure.  This made the final integration much easier, even with the Random Forest, since the sentiment analysis is actually the part of the code that takes the longest to run, (by far, assuming the number of trials of the random forest regression is less than around 10000,) so avoiding issues there is very important.  One thing that we would change is the way we integrated the poll data.  This was actually done by hand, since we used dictionaries in generating the rest of the data, the order of the candidates could not be predicted, and as a result, we had to go and manually assign the correct poll data to each candidate, for each debate.  This did not pose the most ridiculous of problems, as we were limited by the fact that we could only get data for the general elections each cycle, but it would cause serious problems were we able to find data for primary elections.  

####Division of Labor
This part of the project actually went very well.  Nobody was overwhelmed with more work than they expected and when it came time to integrate, the independent work that we did came together without too much of a headache.  

####Bug Report
Because the debates we were pulling were formatted in a variety of ways, it was difficult creating parsing scripts that would be able to distinguish between formats and behave appropriately. This never manifested itself worse than in the case of one specific transcripth

Applause, laughter, and such comments were in italics, while the names of the speakers were in bold
