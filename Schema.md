# Postgres Database Schema

## `users`

| column name   | data type  | details               |
|---------------|------------|---------------------------|
| `id`          | bigint     | not null                  |
| `username`    | string     | not null, indexed, unique |
| `email`       | string     | not null, indexed, unique |
| `password_digest` | string | not null                  |
| `session_token`   | string | not null, indexed, unique |
| `create_at`       | datetime | not null                  |
| `update_at`       | datetime | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many saves`
+ `has_many boards`
+ `has_many pins`

## `saves`

| column name   | data type  | details                    |
|---------------|------------|--------------------------------|
| `id`          | bigint     | not null                       |
| `user_id`     | string     | not null, indexed, foreign key |
| `pin_id`     | string     | not null, indexed, foreign key |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

+ `user_id` references `users`
+ `pin_id` references `pins`
+ index on `[:pin_id, :user_id], unique: true`
+ `belongs_to pin`
+ `belongs_to user`

## `board`

| column name   | data type  | details                    |
|---------------|------------|--------------------------------|
| `id`          | bigint     | not null                       |
| `user_id`     | string     | not null, indexed, foreign key |
| `pin_id`     | string     | not null, indexed, foreign key |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

+ `user_id` references `users`
+ `pin_id` references `pins`
+ index on `[:pin_id, :user_id], unique: true`
+ `has_many pin`
+ `belongs_to user`

## `pins`

| column name   | data type  | details                    |
|---------------|------------|--------------------------------|
| `id`          | bigint     | not null, primary key          |
| `author_id`   | string     | not null, indexed, foreign key |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `belongs_to author`
+ `belongs_to board`
