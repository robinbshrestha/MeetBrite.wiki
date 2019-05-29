# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `groups`
+ `GET /api/groups` - lists groups
+ `GET /api/groups/:id` - returns a group
+ `POST /api/groups` - creates a group
+ `PATCH /api/groups/:id` - edit a group
+ `DELETE /api/groups/:id` - remove a group

### `events`
+ `GET /api/events` - lists events
+ `GET /api/groups/group_id/events/:id` - returns a event
+ `POST /api/groups/group_id/events` - creates a event
+ `PATCH /api/groups/group_id/events/:id` - edit a event
+ `DELETE /api/groups/group_id/events/:id` - remove a event

### `memberships`
+ `POST /api/memberships` - join a group
+ `DELETE /api/memberships/:id` - leave a group

### `rsvps`
+ `GET /api/rsvps` - lists rsvps to event
+ `POST /api/rsvps` - creates rsvp to event
+ `DELETE /api/rsvps/:id` - remove a rsvp
