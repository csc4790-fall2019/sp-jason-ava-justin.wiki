<h1>Weekly Report</h1>

<h2>9/13/2019</h2>
Started to research different APIs that could be utilized to gather current events and news data points for sentiment analysis. Looked into the different restrictions and costs regarding API uses.  Downloaded Postman and made requests to the APIs and analyzed what the response objects looked like to make sure that we will be able to parse through them.  Had success with News API, Google News API, and the Guardian API.  

Blocked by restrictions regarding the Twitter API, but was able to make some successful queries.

<h2>9/20/2019</h2>
Briefly worked on the web aspect of the prototype but did not put much work into the project this week because of three days of interviews.  The interviews have concluded, though, so this will not be a personal roadblock ever again.

Next week's plan is to engage in further development of the front end of the website. Will try to figure out how to integrate React to the Flask stack and set up the flow of data from the API request to the User Interface 

<h2>9/21/2019</h2>
Researched cooperation between Flask and React.js to understand what exactly the tech stack will look like and began integration and troubleshooting.  Also refining API research to specify which ones we will exactly be using and which endpoints we will be calling from each service.  Starting to make calls from Flask and process them by importing the JSON library and picking the most useful to pass to TextBlob, our sentiment analysis generator.


<h2>9/28/2019</h2>

Watching videos and learning more about deploying a React app on a Flask server.  Downloaded both technologies and troubleshooting integration.


<h2>10/11/2019</h2>

This week we implemented an integration of React and Flask and we’re able to see the react components rendered on screen. While this was good experience getting to know the technology, we decided to take a different approach going forward.  Planned out the separation of the business logic layer on the flask layer and will set up an API to communicate with the react front end 

<h2>10/18/2019</h2>

Created endpoint with Flask to respond to requests with JSON.  Starting thinking about how many endpoints will be needed to satisfy all requests.  Made progress processing article headlines into sentiments.