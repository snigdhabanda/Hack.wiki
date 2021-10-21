## Postgres Database Schema 

### `users`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key 
`email` | string | not null, indexed, unique
`first_name` | string | not null, indexed
`last_name` | string | not null, indexed 
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique 
`created_at` | datetime | not null
`updated_at` | datetime | not null 

* index on `email`, unique: true
* index on `first_name`
* index on `last_name`

### `messages`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`body` | text | not null 
`parent_message_id` | text | primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null 

* `user_id` references users
* `parent_message_id` self-references id
* index on `user_id`
* index on [:`message_id`, :`user_id`]

### `channels` 

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`channel_name` | string | indexed, unique, not null 
`message_id` | integer | indexed, foreign_key, not null
`user_id` | integer | indexed, foreign_key, not null
`admin_id` | integer | indexed, foreign_key, not null 
`created_at` | datetime | not null
`updated_at` | datetime | not null 

* `user_id` references users in the channel
* `message_id` references messages in the channel
* `admin_id` references users who have admin settings in the channel
* `index on` [:message_id, :admin_id]

### `dms` 
column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | indexed, foreign_key, not null
`created_at` | datetime | not null
`updated_at` | datetime | not null 

* `user_id` references users in the dm/multi-person group 

### `reacts`

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | indexed, foreign_key, not null
`created_at` | datetime | not null
`updated_at` | datetime | not null 

* `user_id` references users who reacted to that message

### `message_properties` 

column name | data type | details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`channel_id`| integer | indexed, foreign key
`dm_id` | integer | indexed, foreign key 
`react_id` | integer | foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null 

* a joins table storing all the properties of a message
* `channel_id` references the channel the messages belong to
* `dm_id` references the direct message or group message for the message
* `react_id` references the emojis created by users
 