User Sign Up
`/api/auth/signup`
* method = POST
* Authorization
    * N/A

User Log In
`/api/auth/login`
* method = POST
* Authorization
    * N/A

User Log Out
`/api/auth/logout`
* method = GET
* Authorization
    * User must be logged in

View User's Events
`/api/users/:userId/events`
* method = GET
* Authorization
    * N/A

View User's Event Images
`/api/users/:userId/eventImages`
* method = GET
* Authorization
    * N/A

Create Event
`/api/events/new`
* method = POST
* Authorization
    * User must be logged in

View Event
`/api/events/:eventId`
* method = GET
* Authorization
    * If user is not logged in, the event must be public
    * If the event is private, the user must be the owner or an attendee

Edit Event
`/api/events/:eventId`
* method = PUT
* Authorization
    * Logged in user must own the event

Delete Event
`/api/events/:eventId`
* method = DELETE
* Authorization
    * Logged in user must own the event

Create Event Image
`/api/events/:eventId/images`
* method = POST
* Authorization
    * The user must be an owner or attendee of the event

View Event Images
`/api/events/:eventId/images`
* method = GET
* Authorization
    * If the event is public, no login is required
    * If the event is private, the user must be the owner or an attendee

Edit Event Image
`/api/images/:imageId`
* method = PUT
* Authorization
    * Logged in user must own the event image

Delete Event Image
`/api/images/:imageId`
* method = DELETE
* Authorization
    * Logged in user must own the event image


******************************************************************************************************************************************************
Bonus Features

Favorite Event
`/api/events/:eventId/favorite`
* method = POST
* Authorization
    * User must be logged in

Delete Event Favorite
`/api/favorites/:favoriteId`
* method = DELETE
* Authorization
    * Logged in user must own the favorite

View User's Event Favorites
`/api/users/:userId/favorites`
* method = GET
* Authorization
    * Logged in user must own the favorites

Create Group
`/api/groups/new`
* method = POST
* Authorization
    * User must be logged in

View Group
`/api/groups/:groupId`
* method = GET
* Authorization
    * Group must be public if user is not logged in
    * If group is private, user must be a member

Join Group
`/api/groups/:groupId/join`
* method = POST
* Authorization
    * User must be logged in

Edit Group
`/api/groups/:groupId`
* method = PUT
* Authorization
    * Logged in user must own the group

Delete Group
`/api/groups/:groupId`
* method = DELETE
* Authorization
    * Logged in user must own the group

Search Events, Users, and Groups
`/api/search` with search queries
* method = GET
* Authorization
    * None
    * Only public events and groups show when a user is not logged in
    * Private events and groups only show when the logged in user is a member or attendee