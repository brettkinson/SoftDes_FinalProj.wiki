#Our Data

###Sources
![Banner from the American Presidency Project](http://www.presidency.ucsb.edu/images/designstud2009.jpg)   
Debate Transcripts were gathered from the [UCSB American Presidency Project](http://www.presidency.ucsb.edu/debates.php)

Poll Data was gathered from [Gallup](http://www.gallup.com/poll/154559/us-presidential-election-center.aspx)

###Samples

#####Debate Transcripts:
Although we gathered all of our debate data from one website, the actual layout of the transcripts was far from consistent. Some used boldface to denote speakers, some used italics, while some included a table of speakers in the header. Our debate parsing software is able to account for all of these layouts.

######A snippet of debate transcript from 2016
![Sample Primary Debate](https://github.com/brettkinson/SoftDes_FinalProj/blob/master/img/2016_format.png)
######A snippet of debate transcript from 1988
![Sample Presidential Debate](https://github.com/brettkinson/SoftDes_FinalProj/blob/master/img/1988_format.png)


#####Poll Data:
    y1976 = [0, 4, 1, -3, 2, 3]			#Arranged Carter, Ford
    y1980 = [5, -7, 4, 2]			    #Arranged Reagan, Anderson, Reagan, Carter
This data is the change in poll percentage points for each candidate, (the arrangement is for each pair of numbers in the list unless otherwise specified.)  It is important to note that this is not actually saying anything about position in the polls, it is just the change directly after the debate.  