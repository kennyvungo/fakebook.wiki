# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null, indexed.        |
| `last_name`       | string    | not null, indexed.        |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |


+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many posts`
+ `has_many likes`
+ `has_many comments`
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `has_many likes as: :likeable`

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `post_id`         | bigint.   | not null, indexed, foreign key |
| `user_id`         | bigint.   | not null, indexed, foreign key |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to post`
+ `belongs_to user`
+ `has_many likes as: :likeable`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `likeable_id`     | bigint.   | not null, indexed,             |
| `likeable_type`   | string.   | not null, indexed,             |
| `user_id`         | bigint.   | not null, indexed, foreign key |        
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ index on `:user_id,
+ `[user_id, likeable_id, likeable_type]` unique: true
+ `belongs_to user`
+ `belongs_to :likeable, polymorphic: true`


## `friends` JOINS table
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `usera_id`        | bigint    | not null, indexed, foreign key |
| `userb_id`        | bigint    | not null, indexed, foreign key  | 
+ `[usera_id,userb_id]` unique: true
            

