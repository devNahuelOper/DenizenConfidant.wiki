## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
## `users`
 - `GET /api/users/:id` - returns the user's profile page
 - `POST /api/users` - sign up, create a profile page

## `session`
 - `POST /api/session` - log in
 - `DELETE /api/session` - log out

## `events`
- `GET /api/events` - returns featured events at user's location
- `GET /api/events/:id` - returns a particular event
- `POST /api/events` - creates an event
- `PATCH /api/events/:id` - edits an event
- `DELETE /api/events/:id` - removes an event

## `djs`

- `GET /api/djs` - returns index of 100 Djs
- `GET /api/djs/:id` - returns page of specified dj
- `POST /api/djs` - creates a dj page

## `genres`

- `GET /api/genres`- returns all genres
- `GET /api/genres/:id` - returns specific genre