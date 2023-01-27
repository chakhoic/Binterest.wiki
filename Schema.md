# Postgres Database Schema

## users

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| id              | bigint        | not null                  |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| create_at       | datetime      | not null                  |
| update_at       | datetime      | not null                  |

index on username, unique: true
index on email, unique: true
index on session_token, unique: true
has_many saves
has_many likes
has_many posts

## likes and saves

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null                       |
| user_id         | string        | not null, indexed, foreign key |
| post_id        | string        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

user_id references users
posts_id references posts
index on [:post_id, :user_id], unique: true
belongs_to post
belongs_to user

## posts

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| author_id       | string        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

author_id references users
index on author_id
belongs_to author






