# Schema Information

## users

|column_name|data_type|details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed|
|email|string|not null, unique|
|avatar_url|string|not null|
|password_digest|string|not null, unique|
|session_token|string|not null, unique, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## channels

|column_name|data_type|details|
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## messages

|column_name|data_type|details|
|---|---|---|
|id|integer|not null, primary key|
|body|text|not null|
|author_id|integer|not null, foreign key (references users), indexed|
|channel_id|integer|not null, foreign key (references channels), indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## channel_users

|column_name|data_type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key (references users), indexed|
|channel_id|integer|not null, foreign key (references channels), indexed|

## channel_messages

|column_name|data_type|details|
|---|---|---|
|id|integer|not null, primary key|
|message_id|integer|not null, foreign key (references messages), indexed|
|channel_id|integer|not null, foreign key (references channels), indexed|
 