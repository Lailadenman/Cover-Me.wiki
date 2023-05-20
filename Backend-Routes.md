# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users 
* Users can sign up for a new account as well as login and log out 
  * `POST /api/login`
  * `POST /api/signup`
  * `POST /api/logout`

## Groups
* A logged in user can create, edit, and delete groups that they own and view the groups they belong to
  * `GET /api/groups/`
  * `GET /api/groups/:id`
  * `POST /api/groups`
  * `PUT /api/groups/:id`
  * `DELETE /api/groups/:id`
## Events
* A logged in user can create, edit, and delete calendar events they own and view all calendar events
  * `GET /api/events/`
  * `GET /api/events/:id`
  * `POST /api/events`
  * `PUT /api/events/:id`
  * `DELETE /api/events/:id`

## Search
* A logged in user can search for other users by name and calendar events by date
  * `GET /api/search/users/:name`
  * `GET /api/search/events/:date`