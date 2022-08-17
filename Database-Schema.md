# User

| Field         | Type          | Required   |
| ------------- | ------------- | ---------- |
| id            | primary       | y          |
| email         | string        | y          |
| username      | string        | y          |
| password      | string        | y          |
| first_name    | string        | y          |
| last_name     | string        | y          |
| deleted_at    | datetime      | n          |
| created_at    | datetime      | y          |
| updated_at    | datetime      | y          |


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
