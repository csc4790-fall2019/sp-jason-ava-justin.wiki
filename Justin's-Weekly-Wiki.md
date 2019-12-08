# Weekly Report 
### 9/13/2019
This weeks work was mostly focused on research and understanding what exactly our group is trying to do. A key component of our projects involves getting data for sentiment analysis. This week I did some research into what possible APIs we would be able to use. I did some research on the New York Times and CNN APIs, and I think we would be able to use them. 

Next weeks plan is for our group to finalize our tech stack and start building the skeleton frame of our project. Once we have this, we can divide our tasks and start building. Furthermore, we need to figure out exactly what information we want to store in the database. 

There are no current roadblocks in the way. 

### 9/20/2019
The week's work was mostly focused on setting up our tech stack. I did some more research on how to use Python and React in one application. Furthermore, we are going to be using Flask, so this week Jason, Ava, and I met up to install Flask and we created the run.py python script. In the run.py class, we will be using the TextBlob library to do sentiment analysis, as well as other python libraries and apis. 

Next weeks work will be focused on adding features to the run.py class. We will need to use a stock api to gather sotck data about a company. Furthermore, we will need to work on how to gather news feed and other information into a database or resource so that we can feed that data into the TextBlob library to run sentiment analysis for a polarity score. Next week we will also begin working on the front end of our application. We will also need to figure out what database we will use. 

Some road blocks we will need to look into are how to use react and python togther. 

### 9/27/2019
In this week's work, me, Jason, and Ava worked togther to begin adding new features to our run.py class. We used the Alpha Vantage API to retrieve stock data and information. We set up the API and began doing some testing to see how well it worked. For this, we also created the graph.html. I worked on making the .html page to display the stock data using the Google Charts API. Our project was intended to use React for the front-end; however, there were some time contrants for in our group, so we just decided to create a simple html page for a POC. Alot of my work this week was focused on making the temporary html page. I also began to familiarize myself with the different methods of a TextBlob object, and began testing different use cases for it. We used the TextBlob with a sample news article title and displayed the results on the html page. 

Next weeks work will focus on transitioning the html front end into a react front end. We will also begin using news article APIs, such as the New York Times API to retrieve information about a company. We will need to work on how we will retrieve all this data from the APIs we use and figure out where we will store that information. The next step after that will be sending that data into the TextBlob library to get a polarity score. 

There are no new road blocks.

### 9/27/2019
I have been doing some research on how to use python and react in the same application. We are trying to switch from an HTML front end to React.  

More updates to come.

### 10/10/2019
In this week's work, I had spent a lot of time setting up our template for our web app with python-flask as the back end and react as the front end. I had found a template for how to do this on Github, so I was learning how to use it and seeing if it could work. Up until class on Thursday, it seemed promising. However, in class we realized that it would be a lot easier to completely separate the back end and the front end and create a REST api between the two. Me and Jason has started looking into this on Thursday, and it seems way easier than what we had. 

In next week's work we will continue looking into this REST api and separating the business logic and the front end. I think it makes much more sense, and we will create different apis and send data in json formats that the front end will will use. 

I do not think there are any road blocks as of now.  

### 10/24/2019
This week's work was mostly focused on connecting the front end with the back end, so that React would consume an API from Flask and Python. We used Flask to create a REST API and had React consume the API by making HTTP requests to it. I spent a lot of time looking into how to make any APIs that we would need. I first made the stockdata API. A user would call this API and ask for stock data about a given company for a given month. Then I started the polarity API in which a user would call this API and ask for the polarity score for a given company. It was interesting building out these APIs, especially when Jason was using the stockdata API in the front end and thinking about how end users should use it and what exactly the data should look like. 

Next weeks work will consist of further building out and polishing other APIs that will be used, especially the Polarity score API. Some work will need to be done in gathering data from news article APIs to run a polarity analysis on. Furthermore, now that the Front-end is fully react, we could begin polishing the front end with more features. 

No current roadbloacks. 

### 11/1/2019
This week's work was mostly focused on making the polarity scores API. A user would call this API and ask for the polarity data for a given company. In our application, this data will be plotted on the same graph as the stock data. Since the stock data API we currently have right now returns stock data for a given month, the polarity scores will need to be for a given month. Furthermore, because of this, we will need to run sentiment analysis on news information for each day, or at least the same time frame as the stock data, which is every day for a month. Right now, the way I built the polarity api is to create a dictionary called daily_news whose keys are the days of a given month and values are the news feeds of that company. 

In the next coming weeks, we will need to populate this dictionary with data from news feed APIs, twitter, etc. I then created a method that iterates through a dictionary d, and creates a new dictionary with its values being the polarity score of the values of d. As of now the polarity API is set up to return a dictionary of polarity scores, which a user of the front end could parse through and in our case, plot on a graph. 

I have also been looking into other uses of the alphavantage api to possibly give us stock data for more than one month. It essentially all depends on how much data we can get from news feeds and what not. 

There are no current road blocks. 

### 11/8/2019

This week I spent a little bit of time finalizing the polarity API I had started last week. I think it is about ready to begin feeding data into to further test it. Therefore, the rest of my work this week was spent looking into News Feed APIs to use in our project. Right now, I am at a point where I just need to gather data. I have been looking into a few News APIs such as Times New Roman and NEWS. I started setting up the NEWs API and going through its documentation to figure out the best way to use it. I created a method that given a company name and date range returns articles in that range with the given company mentioned in the article or the title. I have also been cleaning up our repo and deleting unnecessary code. 

Next weeks work will be to start feeding the outputs of these APIs into the polarity method I wrote last week. 

There are no current roadblocks. 

### 11/14/2019

As I stated last week, this weeks work was a lot about getting data from different news APIs such as guardian and news. I began working more on the news API until I realized the free version of the api only let me query for the past two months. This was very annoying becuase that was never mentioned on their site. After Ava had finished a lot of the Guardian API, I began to test it with the polarity API. Most of the work this week was making the Polarity API more refined. I added to parameters to it for startDate and endDate so that a user could query it for polarity of a company for a given date range. The polarity api then calls the guardian api which returns a dictionary of titles pertaining to the company specified in the request. I then had the polarity API send that dictionary into a method that would run the polarity on the given titles and return that. Once that was done, I sorted the dicted by date. 

Furthermore, we realized that since the guardian api takes key words such as 'Google' and not their ticker 'GOOGL', I made a dictionary that has a bunch of popular companies and their tickers. The polarity api checks the ticker passed into it, and calls the guardian api with the string related to that ticker. 

I also added some errorhandlers in case a user put a wrong date format or invalid ticker. There was a good amount of time spent connecting togther different methods and apis in this week, but I think we are at a good spot. 

One of the questions we had was what to do when a api returns back ALOT of information and takes a very long time and how to shorten that. We will ask more in class. Other than that no roadblocks. 

### 11/21/2019

Most of my work this week was looking into using a database for our project. We decided that we will need to store polarity scores about a company in a database, so that the wait time of the application is reasonable. In our sprint, we showed that it takes about 14 seconds to run the news apis for a single month, so if we expand our application to show stock data for an entire year it would take way too long of a wait time. Therefore, we decided to use a database. I have been looking in AWS Dynamo DB as our option. It took me some time to set it up and configure the db but I have a small temporary version of it set up. A lot of my time has been understanding how to use it. With the remaining time I have this week, I will get it ready to be used with data we need in our Project and begin populating it. The other focus of my week was expanding the stock data to be a year and not just one month. 

There do not seem to be any current roadbloacks. 

### 11/30/2019

This weeks work was soley focused on the dynamoDB database. I spent a lot of time configuring it, and getting it ready for use. I made sure that the DB was cloud base, so I made sure I could access it on another laptop while I was home at Thanksgiving, which it is in fact is. After that I realized the original schema I had created was not goood, so I redesigned it with a new composite primary key. After this I began to actually put data into it by calling the polarity api we wrote and putting that data into the database. From here I began querying the DB to make sure that was working. (this is where I realized I had a problem with the original schema and had to change it). After making some changes, scrapping the old table I had, I made a new one. I was able to successfully query the database. An example query I did was retrieving all the polarity scores for the month of April and the Company being Google, which it was able to succesfully return. 

Moving forward, I will continue to populate the DB, and then move my queries to the polarity API we have. There are no current roadblocks. 

### 12/8/2019

I had an extremely busy week, so I was not able to work much on the project. However, I finished up all my other work yesterday, so today I will begin really grinding on the project. Rest of the update will come later today. 

*Update:
I finished populating the DB with all the polarity scores and company information for Microsoft, Telsa, Apple, and Facebook. I then created a v2 of the polarity api that queries the DB based on company, startDate, and endDate passed to the api. So essentially now we have two polarity apis (v1 and v2) that do the same thing but v2 queries the DB. The new api is extremely fast (obviously). I might start adding more companies into the DB besides Microsoft, Telsa, Apple, and Facebook.