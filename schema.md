# Postgres Database Schema

## `users`
| column name      | data type       | details                   | 
|:-----------------|:---------------:|:--------------------------|
|`id`              |integer          | not null, primary key     |
|`username`        |string           | not null, indexed, unique |
|`email`           |string           | not null, indexed, unique |
|`password_digest` |string           | not null                  |
|`session_token`   |string           | not null, indexed, unique |
|`created_at`      |datetime         | not null                  |
|`updated_at`      |datetime         | not null                  |
* index on `username, unique:true`
* index on `email, unique:true`
* index on `session_token, unique:true`

## `messages`
| column name  | data type       | details.                     | 
|:-------------|:---------------:|:-----------------------------|
|`id`          |integer          |not null, primary key.        |
|`author_id`   |integer          |not null, indexed, foreign key|
|`content`.    |text             |not null |
|`channel_id`  |integer          |indexed, foreign key          |
|`created_at`  |datetime         |not null|
|`updated_at`  |datetime         |not null|
* `author_id` references `users`
* `server_id` references `servers`
* index on `author_id`

## `servers`
| column name  | data type       | details                | 
|:-------------|:---------------:|:-----------------------|
|`id`          |integer          |not null, primary key|
|`server_name` |string           |not null, indexed |
|`owner_id`    |integer          |not null, indexed, foreign key|
|`members_id`  |integer          |not null, indexed, foreign key|
|`created_at`  |datetime         |not null|
|`updated_at`  |datetime         |not null|
* `owner_id` references `users`
* `members_id` references `users`
* index on `server_name`
* index on `owner_id`
* index on `members_id`

## `channels`
| column name  | data type |details |
|:-------------|:---------:|:-------|
|`id`          |integer    |not null, primary key|
|`channel_name`|string     |not null, indexed |
|`server_id`   |integer    |not null, indexed, foreign key|
|`created_at`  |datetime         |not null|
|`updated_at`  |datetime         |not null|
* `server_id` references `server`
* index on `[server_id, channel_name], unique: true`