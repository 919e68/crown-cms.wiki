# User

| Field         | Type          | Required   |
| ------------- | ------------- | ---------- |
| id            | primary       | yes        |
| email         | string        | yes        |
| username      | string        | yes        |
| password      | string        | yes        |
| first_name    | string        | yes        |
| last_name     | string        | yes        |
| deleted_at    | datetime      | no         |
| created_at    | datetime      | yes        |
| updated_at    | datetime      | yes        |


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
