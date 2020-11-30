## Components
*  Root
   * App
     * Header
        * UserBar
           * Login/Register
           * My Profile
           * My Events
           * Logout
        * NavBar
           * Logo - Home Button
           * DJs
           * Events
           * Genres
           * Search
     * Main Component
       
     * Footer
##  Routes
* /
  * SplashPage
* /login
  * LoginForm
* /signup
  * SignupForm
* users/:user_id
  * UserProfile
* users/:user_id/events
  * UserEvents
* /events
  * EventIndex
* /events/:eventId
  * EventShow
* /events/new
  * CreateEventForm
* /events/:eventId/edit
  * UpdateEventForm
* /djs
  * DjIndex
* /djs/new
  * DjForm
* /djs/:djId
  * DjShow
* /genres
  * GenreIndex
* /genres/:genreId
  * GenreShow
* /news/:newsId
  * NewsShow
* /search
  * SearchPage