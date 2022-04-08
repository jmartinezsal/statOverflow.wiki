# Front-End Routes

## <code>/signup: </code>
Allows for new users to signup on the website.

* GET - /signup
* POST - /signup

## <code>/login: </code>
Allows current users to login and brings them to the topquestions area of their profile page. There will also be a demo user button which signs a user up with random credentials and signs them in for the purpose of quickly demoing the website.

* GET - /login
* POST - /login


## <code>/:id </code>
The questions page is displayed on the main route mainly for users that are not yet members

* GET - /
* POST - /new
* PUT - /:id/
* DELETE - /

## <code>/:id/answers</code>
Displays the answers of particular answers by id

* GET - /:id
* POST - /:id/new
* PUT - /:id/answers/:id
* DELETE - /:id/answers/

## <code>/:id/answers</code>
Upvoting and downvoting on answers to determine the quality of responses.

* GET - /:id/answers
* POST - /:id/answers

## <code>/logout</code>
Logs the user out of the site and returns them to the root page.

* POST = /