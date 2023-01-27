# Schema

## Tables



### Users

id: bigint, primary key

username: string, unique, present, indexed

password_digest: string, present, length > 6, contains at least 1 capital & lowecase letter and 1 special character

session_token: string, present, unique, indexed

created_at: datetime, present

updated_at: datetime, present




### Questions

id: bigint, primary key

asker_id: reference (bigint), present, foreign key to Users

title: string, present, indexed

body: text

created_at: datetime, present

updated_at: datetime, present



### Answers

id: bigint, primary key

answer_author: references (bigint), foreign key to Users, present

body: text, present, length > 1

created_at: datetime, present

updated_at: datetime, present



### Comments

id: bigint, primary key

parent_answer: references (bigint), foreign_key to Answers

parent_question: references (bigint), foreign_key to Questions

created_at: datetime, present

updated_at: datetime, present



### Votes

id: bigint, primary key

voter: references (bigint), foreign_key to Users, present, unique on [voter, answer] and [voter, question] and [voter, comment] (a user can only vote once on an answer, etc)

voted_question: references (bigint), foreign_key to Users

voted_answer: references (bigint), foreign_key to Answers

voted_comment: references (bigint), foreign_key to Comments

Only one of voted_question, voted_answer, and voted_comment exists for a given vote 

created_at: datetime, present

updated_at: datetime, present







