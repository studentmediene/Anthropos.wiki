**Front-end** \n
Languages: Javascript, html, css. 
Framework: AngularJS and Twitter Bootstrap. 
Every page is switched to by ng-views, with the index.jps as a  "universal" banner. I.e. shows up on every page (except for login-screen, which is a standalone display-page).
Every view has its own javascript controller, which in turn is distributed through app.js. 
Main form of communication between front-end and back-end is JSON. 
A user that is logged in may have priviliges that allow it to perfom actions and view pages that otherwise is not accessible to ordinary users, such as creating a new user (because we are too lazy to do it ourself.)
main.css contains customizations of some bootstrap lines, as well as (mainly) look-pretty-for-me code.