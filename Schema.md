## `users` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `user_name` |    string   |   not null, indexed |
| `password_digest` | string | not null|
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|


## `requests`
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `host_id` |  integer | not null |
| `group_id` |  integer | not null |
| `access_type` |  string | not null |

## `groups` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `group_name` |    string   |   not null, indexed |
| `total_karma` |  integer | not null |
| `host_id` |  integer | not null |
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|


## `karmas` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `group_name` |    string   |   not null, indexed |
| `password_digest` | string | not null|
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|