# Backend Routes

## HTML

+ `GET /` `static#root`

## API Endpoints

### `users`
+ `POST /api/users` - create account

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

Note: (a) the interpretation of index as get all may be controversial; a different option would be to constrain by some form of relevance, recent questions, a sampling, etc; (b) The api/question GET is the big one -- 

### `questions`
+ `GET /api/questions` - gets all questions and their votes
+ `GET /api/questions/:id` - get a specific question, its votes, all answers to it, and all votes for those answers
+ `POST /api/questions` - creates a question
+ `DELETE /api/questions/:id` - delete a question
+ `PATCH /api/questions/:id` - update a question

Note: (a) there is no general index for answers -- rather, the index is up to question; (b) there is no show for answers (or for comments), for there is no use-case in which only a1 to q1 would be required, and not also a2 to q1, a3 to q1, etc. -- if we need a1-ak to q1, why not fetch them all at once? This is what the questions show does -- it gets all answers and all comments to those answers.

### `answers`
+ `POST /api/answers` - creates an answer to a specific question
+ `PATCH /api/answers/:id` - updates a specific answer
+ `DELETE /api/answers/:id` - deletes an answer


### 'votes'
+ `POST /api/upvotes` - either destroys downvote or creates upvote
+ `POST /api/downvotes` - either destroys upvote or creates downvote

Note: (a) comments are up to answer; (b)/(c) as above, mutatis mutandis; (d) note the simplified routing as opposed to doubly nested -- I assume that's better.


### `comments`
+ `POST /api/answers/:id/comments` - creates a comment to a specific answer
