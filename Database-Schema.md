# User

| Field         | Type          | Allow Null |
| ------------- | ------------- | ---------- |
| id            | primary       |            |
| email         | string        |            |
| username      | string        |            |
| password      | string        |            |
| first_name    | string        |            |
| last_name     | string        |            |
| deleted_at    | datetime      | y          |
| created_at    | datetime      |            |
| updated_at    | datetime      |            |


# Session

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| user_id       | bigint        |
| token         | string        |
| expires_at    | datetime      |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |


# Project

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| user_id       | bigint        |
| name          | string        |
| description   | string        |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |


# Entity

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| project_id    | bigint        |
| name          | string        |
| description   | string        |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |

# Field

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| entity_id     | bigint        |
| name          | string        |
| type          | enum [int]    |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |


# Value

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| field_id      | bigint        |
| value         | string        |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |
