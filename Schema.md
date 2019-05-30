## Users
| Column Name       | Data Type| Details  |
| ------------- |------------- | -----|
| id            | integer      | not null, primary key |
|location_id    | integer      | not null, indexed, foreign key |
| name          | string       |   not null, indexed |
| email         | string       |    not null, indexed, unique |
| session_token	     | string     |   not null, indexed, unique |
| password_digest | string     | not null |
| created_at	| datetime      |    not null |
| updated_at	| datetime      |    not null |
* index on location_id and name
* index on email and session_token unique: true
* location_id references location

## Groups
| Column Name       | Data Type| Details  |
| ------------- |-------------| -----|
|id             | integer     |not null, primary key
|organizer_id   | integer     | not null, indexed, foreign key
|location_id    | integer     | not null, indexed, foreign key
|title          | string      | not null
|description     text         | not null
| created_at	| datetime      |    not null |
| updated_at	| datetime      |    not null |
* index on organizer_id and location_id
* organizer_id references users
* location_id references location

## Events
| Column Name       | Data Type| Details  |
| ------------- |-------------| -----|
|id             |integer      |not null, primary key
|group_id|	integer       | not null, indexed, foreign key
|host_id|	integer       | not null, indexed, foreign key
|location_id|	integer       | not null, indexed, foreign key
|name|	string|	not null       |
|description|	text|	not null
|date|	date|	not null
|start_time|	datetime|	not null
|end_time|	datetime|	not null
|created_at|	datetime|	not null
|updated_at|	datetime|	not null
* index on group_id, host_id, location_id
* group_id references groups
* host_id references users
* location_id references location

## Memberships
| Column Name       | Data Type| Details  |
| ------------- |-------------| -----|
|id|	integer|	primary key
|user_id|	integer|	not null, indexed, foreign key
|group_id|	integer|	not null, indexed, foreign key
|created_at|	datetime|	not null
|updated_at|	datetime|	not null
* index on user_id and group_id
* user_id references users
* group_id references groups

## RSVPS
| Column Name       | Data Type| Details  |
| ------------- |-------------| -----|
|id|	integer|	not null, primary key
|user_id|	integer|	not null, indexed, foreign key
|event_id|	integer|	not null, indexed, foreign key
|status|	boolean|	not null, indexed, foreign key
|created_at|	datetime|	not null
|updated_at|	datetime|	not null
* index on user_id, event_id and status
* user_id references users
* event_id references events

## Locations
| Column Name       | Data Type| Details  |
| ------------- |-------------| -----|
|id|	integer|	not null, primary key
|loc_name|	string|	   not null, indexed, 
|lat|	float|	not null
|long|	float|	not null
|created_at|	datetime|	not null
|updated_at|	datetime|	not null
* index on loc_name