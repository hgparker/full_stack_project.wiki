# Backend Routes

## HTML

+ `GET /` `static#root`

## API Endpoints

### `users`
+ `POST /api/users` - create account

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `questions`
+ `GET /api/questions` - gets all questions and their votes
+ `GET /api/questions/:id` - get a specific question, its votes, all answers to it, and all votes for those answers
+ `POST /api/questions` - creates a question
+ `DELETE /api/questions/:id` - delete a question
+ `PATCH /api/questions/:id` - update a question

Currently, (a) question index fetches all questions, but it may be useful in the future to have it fetch and display only some subset constrained by relevance of recentness. (b) question show fetches a ton of data, (i) a question, (ii) all votes about that question, (iii) all answers to that question, and (iv) all votes about those answers.

### `answers`
+ `POST /api/answers` - creates an answer to a specific question
+ `PATCH /api/answers/:id` - updates a specific answer
+ `DELETE /api/answers/:id` - deletes an answer

There is no index for answers, as it only makes sense to view answers in the context of their question. Likewise, there is no show for individual answers, but only a show for individual questions which includes all their answers.

### 'votes'
+ 'POST /api/votes' -- enter vote which is complicatedly processed, returns new entry-slice

Votes are polymorphic -- they may belong either to questions or answers. When a vote is received, the database checks to see if there is a contrary or equivalent vote. If contrary, it destroys it. If equivalent, it does nothing. Otherwise, it enters in the new vote.
