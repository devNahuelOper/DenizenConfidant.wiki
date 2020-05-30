## Components
*  Root
   * App
     * Header
        * UserBar
          * Login/Register
          * Music Jobs
          * Basket
        * NavBar
          * Logo
          * Magazine
          * Listings
          * Music
          * Search
        * EventsBar
          * Calendar (5-day span)
     * Main Component
     * Footer
     * Routes

##  Routes
* /
  * splash page
* /login
  * SessionForm
* /signup
  * SessionForm
* users/:user_id
  * ProfileComponent
* /events/new
  * EventForm
* /events/:eventId
  * EventShow
* /events/:eventId/edit
  * EventForm
