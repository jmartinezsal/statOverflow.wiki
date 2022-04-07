## Users API
  ### viewing a user profile
 GET "/user/:id"
  ### create a user
 POST "users"
  ### edit a user profile for authorized user
 PUT/PATCH "users/:id"
  ### delete a user profile for authorized user
 DELETE "users/:id"

## Questions API
  ### view a question
 GET "/questions/:id"
  ### post a question
 POST "/questions"
  ### delete a question for authorized user
 DELETE "/question/:id"
  ### edit a question for authorized user
 PUT/PATCH "/questions/:id"

## Answers API
  ### submit an answer
 POST "questions/:id/answers"
  ### edit an answer for authorized user
 PUT/PATCH "answers/:id"
  ### delete an answer for authorized user
 DELETE "answers/:id"

## UpVotes API
  ### submit an UpVote
 POST "questions/:id/upVotes"
  ### delete an UpVote for authorized user
 DELETE "upvotes/:id"

## Downvotes API
  ### submit a DownVote
 POST "questions/:id/downVotes"
  ### delete a DownVote for authorized user
 DELETE "downVotes/:id"