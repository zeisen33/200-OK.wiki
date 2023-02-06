# Database Schema (using PostgreSQL)

## Tables


### Users
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|bigint|primary key, not null|
|display name|string|unique, not null, indexed|
|email|string|unique, not null, contains '@' and '.' somewhere after it|
|password_digest|string|not null|
|session_token|string|not null, unique, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|
  * Has_many Questions
  * Has_many Answers
  * Has_many Votes
  * Has_one Solution, through Answers
  * Has_many Comments


### Questions
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|bigint|primary key, not null|
|asker_id|bigint|not null, foreign key to Users|
|title|string|not null|indexed|
|body|text|less than 1000 characters|
|created_at|datetime|not null|
|updated_at|datetime|not null|
  * Belongs_to Users
  * Has_many Answers
  * Has_many Comments


### Answers
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|bigint|primary key, not null|
|answer_author|bigint|foreign key to Users, not null|
|body|text|present, length > 1|
|created_at|datetime|present|
|updated_at|datetime|present|
  * Belongs_to Questions
  * Belongs_to Users
  * Has_many Votes
  * Has_one Solution


### Votes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|bigint|primary key, not null|
|voter|bigint|foreign_key to Users, not null, unique on [voter, answer] and [voter, question] and [voter, comment] (a user can only vote once on an answer, etc)|
|voted_answer|bigint|foreign_key to Answers|
|direction|string|not null|
|created_at|datetime|present|
|updated_at|datetime|present|
  * Belongs_to Users
  * Belongs_to Answers


### Solution
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|bigint|primary key, not null|
|parent_question|bigint|foreign_key to Questions, not null|
|accepted_answer|bigint|foreign_key to Answers, not null|
  * Belongs_to Answers
  * Belongs_to Questions, through Answers


### Comments
|Column Name|Data Type|Details|
|-----------|---------|-------|
|id|bigint|primary key, not null|unique on [parent_answer, parent_question]|
|commenter|bigint|foreign_key to Users, not null|
|parent_question|bigint|foreign_key to Questions, not null|
|body|string|not null, less than 255 characters|
|created_at|datetime|not null|
|updated_at|datetime|not null|
  * Belongs_to Users
  * Belongs_to Questions