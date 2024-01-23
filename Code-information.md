# index.html
_index.html_ is the main page of the website. The user will find here the navigation, messaging board and the ability to log into the website using their google account. If the user chooses to log in they will have their name displayed with every message they send, they will also be able to edit and delete the messages they have posted on the messaging board. 
The user also has the ability to switch from dark theme to light theme which is located in the navigation bar. 

All the javascript is being run on the index.html page. 
We first have _navigation.js_ which is the main file that switches the color themes of the page for the light/dark theme. This works by changing out the classes used in css from normal to the key work “dark”. 
We also have the event listeners for the mobile version navigation. When we are in the mobile version there will be an icon for the navigation to appear. The user will be able to click on it and it will display a full screen navigation.

## index.js
In _index.js_ we are importing everything that is needed from firebase and also importing every function that created our html elements.
We have variables which are declared for firebase. 
There is the database query which decides how the database will be structured. 
We have the firebase function which checks if the user is logged in/has logged in or not. If the user has logged in it will set two variables the username and user id which will be used later to post the message.

We have _handleMessageCreating_ which sets the database values and sends off the data to the database. This function is called when creating a message, we then call the render function which will build the html elements for the new message sent. There is also the _handleMessageEdit_ function which is only triggered when the user presses on the edit button on one of their messages. When the edit button is pressed the editmode will be set to true.

Then we have the delete function. The delete function will find the message id and delete from the database then update the front page.

We have the render function which is called every time the html needs to update/add a new element. This function will call different functions with different arguments.

## auth.js
The auth file uses the google authentication pop up from firebase. 
We first have a listener which listens for any changes when it comes to the user. 
We have the function which triggers the google authentication pop up and checks the credentials of the user. Then there is a feature which was implemented _by Andrea in group 5._ This feature will play a sound when the user logs in successfully.
Then we have a function which will trigger when the user is logging out of the website. 

## header.js
_Header.js_ generates the header where we have the welcome message plus the person's username and also the login/logout button. There is an if statement which will check if the user is logged in or not, if the user is logged in it will use the users display name from the google log in otherwise it will just say  “Hello stranger” id no user is logged in.

## messageForm.js
The message form will import variables from the _index.js_ to be able to check the state of the message. We have if statements which will check if edit mode is true, then it will add the class “edit” to the element. Then if edit mode is true we trigger the _handleMessageUpdate_ function in _index.js_ otherwise it will trigger the _handleMessageCreating_ function which will create a new message. 
In this file we also create all the HTML elements for the input and buttons used to send a message and edit a message.

## messageList.js
This file will create the message list which is displayed on the page. Here you can see a few of the newest messages posted by people. The function here will create the HTML elements which is a `<ul>` with `<li>`, the value of these elements will be assigned as well. Then we will check for every message if the user who is currently logged in is the owner. If they are, the user will be able to see an edit and delete button otherwise nothing will be displayed.
