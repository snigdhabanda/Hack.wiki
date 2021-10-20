## Postgres Database Schema 

### users 

column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key 
email | string | not null, indexed, unique
first_name | string | not null, indexed
last_name | string | not null, indexed 
password_digest | string | not null
session_token | string | not null, indexed, unique 
created_at | datetime | not null
updated_at | datetime | not null 

* index on email, unique: true
* index on first_name
* index on last_name 

### messages

column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
body | text | not null 
parent_message_id | text | primary key
user_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null 

* user_id references users
* index on user_id
* index on [:message_id, :user_id]

### channels 

column name | data type | details
----------- | --------- | -------
channel_name | string | indexed, unique, not null 
message_id | integer | indexed, foreign_key, not null
user_id | integer | indexed, foreign_key, not null
admin_id | integer | indexed, foreign_key, not null 
created_at | datetime | not null
updated_at | datetime | not null 

* user_id references users in the channel
* message_id references messages in the channel
* admin_id references users who have admin settings in the channel
* index on [:message_id, :user_id]
* index on [:message_id, :admin_id]


 