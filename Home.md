# Back-end
**Languages**: 
_Java_

**Framwork**:
_Java Spring_

# Front-end
**Languages**: 
            _Javascript, html_ and _css._

**Framework**: _AngularJS_ and _Twitter Bootstrap._ 

Every page is switched to by ng-views, with the _index.jps_ as a  "universal" banner. I.e. shows up on every page (except for login-screen, which is a standalone display-page).

Every view has its own javascript controller, which in turn is distributed through _app.js_. 
Main form of communication between front-end and back-end is _JSON_. 

A user that is logged in may have priviliges that allow it to perfom actions and view pages that otherwise is not accessible to ordinary users, such as creating a new user (because we are too lazy to do it ourself.)

_main.css_ contains customizations of some bootstrap lines, as well as (mainly) look-pretty-for-me code.