# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:user_id` - returns the user information
* `POST /api/users` - sign up
* `GET /api/:user_id/events` - returns events attended by user
* `GET /api/:user_id/organizing` - returns events organized by user
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `events`
* `GET /api/events` - returns relevant events (filtered by `data`/`params`)
* `GET /api/events/:id` - returns event
* `POST /api/events` - creates an event
* `PATCH /api/events/:id` - edit an event
* `DELETE /api/events/:id` - remove an event
### `bookmarks`
* `GET /api/users/user_id/bookmarks` - shows a user's bookmarks 
* `POST /api/events/:event_id/likes` - bookmark an event
* `DELETE /api/events/:event_id/likes` - remove event bookmark