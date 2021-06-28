# Unregistered/Logged-out Users
* users are able to register with DFTG with a unique username, valid email address and password.
* users are able to view a generic splash page that highlights site functionality
* user can sign in to a demo user account to experience site features

# Registered & Logged-in Users
## User Home
* users are able to view their profile page that shows:
  * active or upcoming trips with trip details
  * user vehicle information
  * active/incomplete lists/todos which can be ordered by importance, tag or due date/time.
* users are able to update account information:
  * email address
  * username
  * password
  * vehicle information
* users can perform CRUD operations on their active trips/lists
* users can view links to popular discussions around things that the user has commented on. User can comment on:
  * photos
  * trips and stops
  * lists and list items
  * other comments
## Trip Page
* users are able to invite users as companions/shares on the trip/list
  * Sharing lists give shared users the ability to perform CRUD operations on the shared list(s)
  * Adding companions to a trip allows companions to request additional stops to the driver, add comments, lists and photos to the trip 'album'
* Stops of the trip are displayed in order of arrival, clicking a stop takes you to the stop page.
* public trips are visible to everyone and registered and logged-in users can comment on public trips
* The driver of the trip has the option to "cancel" or "complete" a trip from the trip page.
  * Cancelling a trip with companions requires the driver to state the reason for cancellation
## Stop Page
* Authorized users are able to view details about the stop
  * photos
  * description
  * comments
* Authorized users are able to add/request stops to a trip they are part of
## List Page
* Users are able to perform CRUD operations on lists with color coded list_types
* Users are able to add notes to lists and/or the individual items of a list they have access to.
* Users can share lists with other registered users
* users can comment on lists friends have shared with them.
* users can perform CRUD operations to items of a list
* users can add/remove lists to current trips
  * Removing a list from a trip should not delete a list

## Search
* Users can search site-wide for trips, stops, lists, items, photos, and users using a search bar located in the nav bar
  * Search bar can be filtered by the same, asc/desc, date and number of results.

