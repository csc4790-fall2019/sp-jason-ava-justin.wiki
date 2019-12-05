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

<h2>10/25/2019</h2> 

Got the entire pipeline working properly of Flask as a backend host for APIs communicating with the React frontend.  Also got Google charts working with React on the frontend.  Had to troubleshoot stock data being queried from the AlphaVantage API and sending that to the React frontend to put into Google Charts API.

<h2>11/1/2019</h2> 

Spent a lot time time doing UI updates and figuring out how styling will go.  Looked at template libraries to decide how to style and organize components.   Also began to explore feasibility of using the Twitter API to gather sentiments now that developer account was approved.

<h2>11/8/2019</h2>

Reformatted the front end to not just display data for the TSLA ticker, but to query and display any ticker that is inputted in the front end by the user.  Considered implementing this functionality with a text box, but decided on a dropdown menu so that we can make sure the ticker that is passed to the backend is one that exists.  This design decision may be rethought if additional functionality is needed in the future.

<h2>11/15/2019</h2>

Worked with the Ava and Justin to start getting more titles from various APIs to run sentiment analysis on.  Figuring out how to parse these titles into date seperated categories and plotting them with the corresponding date seperated stock data from alphavantage. Working on plotting these two lines together on the chart to be displayed in the UI.

<h2>11/22/2019</h2>

Researched different component templating libraries to use to style the front end.  Looked into libraries called Rebass and styled-components that are popular for working with React.  Decided to go with Rebass because it is easier to use for simple applications and our page does not need complicated front end functionality.  Began to implement front end with Rebass.

<h2>11/29/2019</h2>

Spent more time getting familiar with Rebass and making some UI updates.  Not too much progress this week due to the holiday.

<h2>12/6/19</h2>

Did some refactoring on the front end to prepare the application for final changes to be made in terms of lengths of time supported by the graph.  Worked with Ava and and Justin on refactoring the backend to look into supporting data from other apis to enhance the accuracy of the data collected.  Also working on expanding time period.
