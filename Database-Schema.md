# User

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | primary       |           |
| email         | string        |           |
| username      | string        |           |
| password      | string        |           |
| first_name    | string        |           |
| last_name     | string        |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


# Session

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| user_id       | bigint        |           |
| token         | string        |           |
| expires_at    | datetime      |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


# Group

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |


# Member

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |


# Project

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| user_id       | bigint        |           |
| name          | string        |           |
| description   | string        | yes       |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


# Entity

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| project_id    | bigint        |           |
| name          | string        |           |
| description   | string        | yes       |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |

# Field

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| entity_id     | bigint        |           |
| name          | string        |           |
| description   | string        | yes       |
| type          | enum [int]    |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


# Value

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| field_id      | bigint        |           |
| value         | string        |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


# Asset
