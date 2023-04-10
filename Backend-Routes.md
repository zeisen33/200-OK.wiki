##  HTML
  * `GET /` - `StaticPagesController#root`

## API Endpoints

### users
  * `GET /api/users/:id` - returns specific user
  * `POST /api/users` - creates user
  * `DELETE /api/users/:id` - deletes user


### session
  * `GET /api/session` - restore session
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### questions
  * `GET /api/questions` - returns questions, for search
  * `GET /api/questions/:id` - returns specific question
  * `POST /api/questions` - creates question
  * `PATCH /api/questions/:id` - edits question
  * `DELETE /api/questions/:id` - deletes question

### answers
  * `GET /api/questions/:question_id/answers/:id` - returns specific answer
  * `GET /api/questions/:question_id/answers` - returns all answers to a question
  * `POST /api/questions/:question_id/answers` - creates answer
  * `PATCH /api/questions/:question_id/answers/:id` - edits answer
  * `DELETE /api/questions/:question_id/answers/:id` - deletes answer

### votes
  * `GET /api/votes` - returns votes, for question show page
  * `POST /api/votes` - creates vote
  * `PATCH /api/votes/:id` - edits vote
  * `DELETE /api/votes/:id` - deletes vote