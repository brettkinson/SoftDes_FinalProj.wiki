#Debate Transcript Parsing
To gather the appropriate data for machine learning, we had to create software that would transform a page of html into a set of numbers encapsulating a candidate's debate performance. Using BeautifulSoup (an html parsing package) and Python's natural affinity for language processing, we've created a program which parses any debate from the previously mentioned website. 

![Program flow]()

###Initial Preparation
The first steps of debate parsing are done using the BeautifulSoup package. We utilize its parsing methods to grab the body of the debate as well as metadata such as the date on which this debate occurred, and whether it was a primary, vice-presidential, or presidential debate. We then extract the text of the debate, encode it as lists of lowercase utf-8 strings, and remove any popular pre-presidential titles (senator, mr, mrs, governor), to simplify name recognition.

###Identifying Participants
The next step of debate parsing is to identify the participants in the debate, and distinguish between the moderators, the guest speakers, random shouts, and more importantly, the candidates.

###Counting
Once the parsed dictionary has been created, we can begin counting all of the relevant information to encapsulate this debate.

###Sentiment Analysis
In order to quantify 