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