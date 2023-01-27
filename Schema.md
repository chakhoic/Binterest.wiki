# Postgres Database Schema

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| id              | bigint        | not null                  |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| create_at       | datetime      | not null                  |
| update_at       | datetime      | not null                  |