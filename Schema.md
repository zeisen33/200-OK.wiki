Schema

Tables

Users
id: bigint, primary key
username: string, unique, present, indexed
password_digest: string, present, length > 6, contains at least 1 capital & lowecase letter and 1 special character
session_token: string, present, unique, indexed
created_at: datetime, present
updated_at: datetime, present

Questions
id: bigint, primary key
asker_id: integer, present, foreign key to Users



