## Users API
  ### viewing a user profile
 GET "/user/:id"
  ### create a user
 POST "users"
  ### edit a user profile for authorized user
 PUT/PATCH "api/users/:id"
  ### delete a user profile for authorized user
 DELETE "users/:id"

## Questions API
  ### view a question
 GET "/questions/:id"
  ### post a question
 POST "/questions"
  ### delete a question for authorized user
 DELETE "api/question/:id"
  ### edit a question for authorized user
 PUT/PATCH "api/questions/:id"

## Answers API
  ### submit an answer
 POST "api/questions/:id/answers"
  ### edit an answer for authorized user
 PUT/PATCH "api/answers/:id"
  ### delete an answer for authorized user
 DELETE "api/answers/:id"

## UpVotes API
  ### submit an UpVote
 POST "api/questions/:id/upVotes"
  ### delete an UpVote for authorized user
 DELETE "api/upvotes/:id"

## Downvotes API
  ### submit a DownVote
 POST "api/questions/:id/downVotes"
  ### delete a DownVote for authorized user
 DELETE "api/downVotes/:id"