##  HTML
  * `GET /` - `StaticPagesController#root`

## API Endpoints

### users
  * `SHOW /api/users/:id` - returns list of questions, answers, and comments from user
  * `GET /api/users/:id` - returns specific user
  * `POST /api/users` - creates user
  * `PATCH /api/users/:id` - edits user
  * `DELETE /api/users/:id` - deletes user


### session
  * `GET /api/session` - restore session
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### questions
  * `GET /api/questions` - returns questions, for search
  * `GET /api/questions/:id - returns specific question
  * `POST /api/questions - creates question
  * `PATCH /api/questions/:id` - edits question
  * `DELETE /api/questions/:id` - deletes question

### answers
  * `GET /api/answers` - returns answers, for question show page
  * `GET /api/answers/:id` - returns specific answer
  * `POST /api/answers` - creates answer
  * `PATCH /api/answers/:id` - edits answer
  * `DELETE /api/answers/:id - deletes answer

### votes
  * `GET /api/votes` - returns votes, for question show page
  * `GET /api/votes/:id` - returns specific vote
  * `POST /api/votes` - creates vote
  * `PATCH /api/votes/:id` - edits vote
  * `DELETE /api/votes/:id` - deletes vote

### comments
  * `GET /api/comments` - returns comments, for question show page
  * `GET /api/comments/:id` - returns specific comment
  * `POST /api/comments` - creates comment
  * `PATCH /api/comments/:id` - edits comment
  * `DELETE /api/comments/:id` - deletes comment

### solutions
  * `GET /api/answers` - returns answers, for question show page
  * `POST /api/solutions` - creates solutions
  * `DELETE /api/solutions/:id` - deletes solution