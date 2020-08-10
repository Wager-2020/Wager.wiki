## `users` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `handle` |    string   |   not null, indexed |
| `email` |    string   |   not null, indexed |
| `password_digest` | string | not null|
|`session_token` | string | not null, indexed, unique|
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

*has_many: wagers;
*has_many: karmas;
*has_many: groups;
*has_many: messages;

## `wagers` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `title` |    string   |   not null, indexed |
| `description` |    string   |   not null |
| `karma_points` |  integer | not null |
| `user_id` | integer | not null |
| `group_id` | integer |  |
| `due_date` | date |  |
| `wager_choices` | integer | not null |
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

/revisit: 24 hour rolling status update?
/revisit: risk scores

*belongs_to: user;
*belongs_to: group;

## `bets` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `user_id` | integer | |
| `wager_id` | integer | |
| `amount_bet` | integer | default to 100 to start with|

## `karmas` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `user_id` | integer | |
| `group_id` |  integer | |
| `total_points` | integer |  |
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

*belongs_to: user;
*belongs_to: group;

## `messages` 
| Column name   |      Data type      |  Details |
|:----------|:-------------|:------|
| `id` |  integer | not null, primary key |
| `body` |  string | not null |
| `author_id` |  integer | not null |
| `group_id` |  integer | |
|`created_at`| datetime | not null|
|`update_at`| datetime | not null|

*belongs_to: user;
*belongs_to: group;




