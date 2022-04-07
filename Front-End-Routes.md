# Front-End Routes

## /signup:
Allows for new users to signup on the website.

* GET - /signup
* POST - /signup

## /login:
Allows current users to login and brings them to the topquestions area of their profile page.

* POST - /topquestions
* GET - /topquestions

## /:id
The questions page is displayed on the main route mainly for users that are not yet members

* GET - /
* POST - /new
* PUT - /:id/
* DELETE - /

## /:id/answers
Displays the answers of particular answers by id

* GET - /:id
* POST - /:id/new
* PUT - /:id/answers/:id
* DELETE - /:id/answers/

## /:id/answers
Upvoting and downvoting on answers to determine the quality of responses.

* GET - /:id/answers
* POST - /:id/answers
* PUT - /:id/answers/
* DELETE - /:id/

## /logout
Logs the user out of the site and returns them to the root page.

* POST = /