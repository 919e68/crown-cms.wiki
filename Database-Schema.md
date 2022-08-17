# User

| Field         | Type          |
| ------------- | ------------- |
| id            | primary       |
| email         | string        |
| username      | string        |
| password      | string        |
| first_name    | string        |
| last_name     | string        |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |


# Entity

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| name          | string        |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |

# Field

| Field         | Type          |
| ------------- | ------------- |
| id            | bigint        |
| entity_id     | bigint        |
| name          | string        |
| type          | enum          |
| deleted_at    | datetime      |
| created_at    | datetime      |
| updated_at    | datetime      |
