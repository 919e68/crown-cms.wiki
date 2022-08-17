# User & Authentication

## User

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


## Session

| Field           | Type          | Nullable  |
| --------------- | ------------- | --------- |
| id              | bigint        |           |
| user_id         | bigint        |           |
| token           | string        |           |
| user_agent      | string        |           |
| ip_address      | string        |           |
| location        | string        |           |
| last_active_at  | datetime      |           |
| expires_at      | datetime      |           |
| deleted_at      | datetime      | yes       |
| created_at      | datetime      |           |
| updated_at      | datetime      |           |


## Access

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| code          | string        |           |
| name          | string        |           |
| description   | string        | yes       |
| allow         | boolean       |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


## Group

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| name          | bigint        |           |
| description   | bigint        | yes       |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


## GroupMember

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| group_id      | bigint        |           |
| user_id       | bigint        |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


## GroupAccess

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| group_id      | bigint        |           |
| access_id     | bigint        |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


## GroupMemberAccess

| Field           | Type          | Nullable  |
| --------------- | ------------- | --------- |
| id              | bigint        |           |
| group_member_id | bigint        |           |
| access_id       | bigint        |           |
| deleted_at      | datetime      | yes       |
| created_at      | datetime      |           |
| updated_at      | datetime      |           |


***
# Content

## Project

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| user_id       | bigint        |           |
| name          | string        |           |
| description   | string        | yes       |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


## Entity

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| project_id    | bigint        |           |
| name          | string        |           |
| description   | string        | yes       |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |

## Field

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


## Value

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| field_id      | bigint        |           |
| value         | string        |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |


## Asset

| Field         | Type          | Nullable  |
| ------------- | ------------- | --------- |
| id            | bigint        |           |
| user_id       | bigint        |           |
| project_id    | bigint        | yes       |
| name          | string        |           |
| size          | string        |           |
| mime_type     | string        |           |
| source        | string        |           |
| deleted_at    | datetime      | yes       |
| created_at    | datetime      |           |
| updated_at    | datetime      |           |
