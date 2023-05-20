# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
* Users can sign up for a new account as well as login and log out 
 * `POST /api/login`
 * `POST /api/signup`
 * `POST /api/logout`

## Groups
* Users can create, join, edit, and delete groups/organizations
 * `POST /api/group`
 * `GET /api/group`
 * `GET /api/group/:id`
 * `PUT /api/group/:id`
 * `DELETE /api/group/id`


## Calendar Events
* Users can create, edit, and delete calendar events
 * `POST /api/event`
 * `GET /api/event`
 * `GET /api/event/:id`
 * `PUT /api/event/:id`
 * `DELETE /api/event/:id`
