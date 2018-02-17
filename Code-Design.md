# BBC News Application
This is a small News Application using the BBC News API, where you are able to search for news articles by selected news outlets, by news topic, or both.  If you choose to run the application from the login page, use the accounts and password predefined in the PHP code or register for a new account, which will live for the duration of the browsing session.  Since I am using server side code, you will need a web server to run the application.  Just put the project in a place where localhost can pick it up once the web server is running.  If you're using Apache, you can clone the project into the htdocs folder that comes packaged with xampp and run it from there.

## UI/Logic Split
The login and registration pages are handled by PHP code since it is horrible practice to authenticate on the client side.

The news searching page makes sends requests using ajax calls and the BBC News API.  The query string used to make requests to BBC News is systematically constructed based on the topic searched, news outlets selected, or both.  All news articles are sorted by most relevant to least relevant.  If only a news topic is searched, 25 news articles from any news outlet is returned.  If only news sources are selected, then 3 top-headline articles per news source are returned.  If a topic is entered and a news source is selected, 3 articles per news outlet pertaining to the topic is returned.  In these latter 2 cases, one call per news sources is made using ajax and the BBC News Api.  For each article, the Title, date, short description and an image are displayed.  Clicking the image will take the user to the article on the news outlet's site.
 
## Styling

Some bootstrap and the flexbox were used to style the application

## Server side coding

To enhance the security of the application, PHP code is used to handle authentication.  Users can register new accounts per session and won't expire until the browser is closed.  Form validation using PHP will let the user know if problems occur during registration or trying to access the BBC news page.

# Tic Tac Toe Game
## UI Logic Split
Tic Tac Toe game using angular JS.  The program lets a player play against a really dumb opponent that fills squares horizontally (There is the option to make the opponent unbeatable using min-max algorithm but the code for this is broken at the moment).  The game controller manipulates a 3x3 2D array and dynamically loads each player's move. The game controller is able to detect the state of the game after each move is made and spits out a message at the bottom notifying you.  
