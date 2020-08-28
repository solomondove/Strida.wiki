# PostGres Database Schema 
## `users`
|column name|data type | details | 
|---|---|---|
|`id` |integer  |  not null, primary key |  
| `email`  | string  |not null, indexed, unique   |  
|`password_digest`|string| not null | 
|`session_token`|string |not null| 
|`created_at`| datetime | not null| 
|`updated_at`|datetime| not null | 
* index on `email, unique: true`
* index on `session_token, unique: true`

## `routes`
|column name|data type | details | 
|---|---|---|
|`id` |integer  |  not null, primary key | 
|`name` |string  |  not null |   
|`distance`  |integer   |not null |  
|`description`  |string   | | 
|`author_id` |integer  | foreign_key, not null, indexed|  
|`created_at`| datetime | not null| 
|`updated_at`|datetime| not null | 
* `author_id` references `users` 
* index on `author_id`

## `waypoints`
|column name|data type | details | 
|---|---|---|
|`id` |integer  |  not null, primary key | 
|`lat` |float  |  not null |   
|`lng`  |float   |not null |  
|`description`  |string   | | 
|`route_id` |integer  | foreign_key, not null, indexed|  
|`created_at`| datetime | not null| 
|`updated_at`|datetime| not null | 
* `route_id` references `routes` 
* index on `route_id`

## `workouts`
|column name|data type | details | 
|---|---|---|
|`id` |integer  |  not null, primary key |  
|`activity_type` |string |not null | 
|`user_id` |integer  | not null, foreign_key, indexed|
|`route_id` |integer  |  foreign_key, indexed|  
|`time_elapsed` |integer  | not null |  
|`average_pace` |integer  |   |
|`created_at`| datetime | not null| 
|`updated_at`|datetime| not null | 
* `user_id` references `users`
* index on `user_id`
* `route_id` references `routes`
* index on `route_id`