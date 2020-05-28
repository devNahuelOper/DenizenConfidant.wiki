**HTML**
* GET / StaticPagesController#root

**Users**
* GET /api/users/:id - returns the user's profile page
* POST /api/users - sign up
* DELETE /api/users/:id - close account

**Session**
* POST /api/session - log in
* DELETE /api/session - log out

**Events**
* GET /api/events - returns featured events at user's location
* GET /api/events/:id - returns a particular event
* POST /api/events - creates an event
* PATCH /api/events/:id - edits an event
* DELETE /api/events/:id - removes an event