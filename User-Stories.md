# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my user name, name, email, password and confirm my password.
    * I would like to be logged in and redirected to profile.
    * So that the process seems to be fluid
  * When I enter my information and it is invalid:
    * I would like the website to tell me which information is incorrect and to keep all the values of my input if they are correct (except my password)
    * So that I can try again and input correct information without redoing the entire form.

### Log in
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on the form.
    * I would like for the website to have my email saved if I have logged in before.
  * I would like the website to log me in upon success of the log-in form and redirect me to a curated list of questions /topQuestions
 * When I enter my information and it is invalid:
    * I would like the website to tell me which information is incorrect and to repopulate all the values of my form if they are correct (except my password)
    * So that I can try again and input correct information without redoing the entire form.

### Demo user
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either /signup or /login pages:
  * I can click on a Demo User button to log me in, which grants me access as a normal user. 
  * So that I can test the sites functionality and features without needing to enter information. 

### Log Out
* As a logged in user, if I want to log out from the website, I would want an accessible button to do so (top of the page) 
    * While on any page of the site: 
    * I can log out my account and be redirected to the home page of the website
    * So that I can easily log out to keep my information secure. 

## statOverFlow Features

## viewing
### viewing questions, answers and votes.
* As a user or guest I would like to easily access a list of content.
  * When I am on the questions page I would like to see the questions with the most answers first.
  * I would like to be able to view a question and it's answer by id: /questions/:id.

### Create and Answer Questions
* As a logged in user, I want to be able to ask questions and answer questions from other users. 
  * When I'm on the /questions/new page:
  * I can write a title, content and submit a new question for the community to see. 
  * So I can share any hardships with the game or provide tips for others to advance in the game.

## Voting
### Vote and downvote questions and answers.
* As a user of the site I would like the ability to upvote (like) or downvote (dislike) questions and answers on the site depending on the merit I deem them to have.
  * to display the merit that users consider them to have.
* I would also like the ability to order results by the amount of positive votes.
  * To discover more relevant results.
   (maybe) reputation system to determine higher credibility in the content, based on upvote/downvote amount.


## updating and deleting
### updating or removing questions and answers
* As a logged in user, I want to be able to modify previously asked questions or proposed answers that belong to myself.
  * For the pages of questions and answers that could display a clickable button for editing and one for removing content.
  * To keep information as relevant as possible and edit mistakes that were made.