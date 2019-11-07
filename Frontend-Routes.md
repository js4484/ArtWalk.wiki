# Frontend Routes
Our components are organized as follows:

* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /feed
  * EventIndex
    * EventIndexItem
* /users/:userId
  * ProfileComponent
  * OrganizingIndex
    * EventIndexItem
  * AttendingIndex
    * EventIndexItem
* /events/new
  * EventForm
* /events/:eventId
  * EventShow
* /events/:eventId/edit
  * EventForm