## `users` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `user_name` |    string   |   not null, indexed |
| `password_digest` | string | not null|
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|