#Debate Transcript Parsing
To gather the appropriate data for machine learning, we had to create software that would transform a page of html into a set of numbers encapsulating a candidate's debate performance. Using BeautifulSoup (an html parsing package) and Python's natural affinity for language processing, we've created a program which parses any debate from the previously mentioned website. 

![Program flow](https://github.com/brettkinson/SoftDes_FinalProj/blob/master/img/transcript_parsing.png)

###Initial Preparation
The first steps of debate parsing are done using the BeautifulSoup package. We utilize its parsing methods to grab the body of the debate as well as metadata such as the date on which this debate occurred, and whether it was a primary, vice-presidential, or presidential debate. We then extract the text of the debate, encode it as lists of lowercase utf-8 strings, and remove any popular pre-presidential titles (senator, mr, mrs, governor), to simplify name recognition.

```
self.type = self.get_type(soup)
self.date = soup.find('span', {'class': 'docdate'}).text.encode('utf-8')
self.page = soup.findAll('td')
```

###Identifying Participants
The next step of debate parsing is to identify the participants in the debate, and distinguish between the moderators, the guest speakers, random shouts, and more importantly, the candidates. To do this, we need to attempt three different methods, since our debates are formatted differently. We begin by returning to the html we initially grabbed, and the text that has been stored in boldface tags, and text that appears more than once we assume to be the bolded name of a speaker during the debate. We perform the same function with italic tags, and if we still haven't succeeded, we identify the first words of each line, and again determine which occur more than once.

```
for ele in page:
    if (ele.find('p') is not None) and (ele.find('p') is not None):
        debateBody = ele.findChildren('span', {'class': 'displaytext'}) + ele.findAll('p')
        break

for para in debateBody:
    if para.find('b') is not None:
```

Once all of that is completed, we perform the relatively simpler step of assigning the appropriate lines of the debate to each candidate, and storing this information in a dictionary.

Now that we've identified all of the potential participants, we need to determine the actual candidates in the debate. We compare each participant's average phrase length and total word count to the average of all the participants, and only select those which are within a certain calibrated number of standard deviations.

```
count_dev = std([self.counts[participant][0] for participant in lens.keys()])
count_most = max([self.counts[participant][0] for participant in lens.keys()])
count_thresh = count_most-(1.5*count_dev)
```

###Counting
Once the parsed dictionary has been created, we can begin counting all of the relevant information needed to encapsulate this debate. We iterate through the parsed transcript to create a candidate word count, then iterate through the full transcript and identify name mentions, and count and assign applause or laughter sections.

```
for para in parsed.values():
    for line in para:
        for participant in participants:
            if participant in line:
                mentions[participant] += 1
```

###Sentiment Analysis
In order to quantify the average sentiment of each debate participant, we employed two separate Python packages - Pattern and Indico. Both packages provided general sentiment analysis, while Indico also gave political sentiment analysis. General sentiment measures the positivity of a speaker's statements and grades them on a scale of 0 to 1 (with 1 being very positive and 0 being the least). Using both packages for this allowed us to track two data points and raised our confidence in the results. Political sentiment grades a statement on its level of liberal- or conservative-ness. This is output as two separate scales, each from 0 to 1, with 0 being not at all liberal or conservative, and 1 being very much so. 

```
poli_get = indicoio.political(line)
conserv += poli_get['Conservative']
lib += poli_get['Liberal']
average_count += 1
```