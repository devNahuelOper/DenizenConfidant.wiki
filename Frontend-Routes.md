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
           * Music
           * Search
     * Main Component
       
     * Footer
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
* /artists
  * ArtistIndex
* /artists/new
  * ArtistForm
* /artists/:artistId
  * ArtistShow
* /artists/:artistId/edit
  * ArtistEditForm
* /bookings
  * BookingIndex
* /bookings/new
  * BookingForm
* /bookings/:bookingId
  * BookingShow
* /bookings/:bookingId/edit
  * BookingEditForm