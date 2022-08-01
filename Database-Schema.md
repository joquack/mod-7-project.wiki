## `users`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| username | string | not null, unique |
| email | string | not null, unique |
| password | string | not null |
| avatar | text | nullable |

## `servers`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer| not null, foreign key |
| server_name | string | not null |
| server_img | text | nullable |
* `user_id` references `users` table

## `channels`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer| not null, foreign key |
| server_id | integer | not null, foreign key |
| channel_name | text | not null |
| description | text | nullable |
* `user_id` references `users` table
* `server_id` references `servers` table

## `messages`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer| not null, foreign key |
| channel_id | integer | not null, foreign key |
| body | text | not null |
| created-at | datetime | not null |
| updated-at | datetime | not null |
* `user_id` references `users` table
* `channel_id` references `channels` table

![image](https://user-images.githubusercontent.com/79065322/182249845-602538eb-08f6-431f-9192-6e93ce0e3c0e.png)
