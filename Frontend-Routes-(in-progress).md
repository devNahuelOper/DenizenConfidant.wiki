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
     * Main Component
        * EventsBar
           * Calendar (5-day span)
        * TodayEvents
        * PopularEvents
        * MagazineBar
           * Calendar (5-day span)
        * News
        * Music
        * DJCharts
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
* /artists/new
  * ArtistForm
* /artists/:artistId
  * ArtistShow
* /artist/:artistId/edit
  * ArtistForm
