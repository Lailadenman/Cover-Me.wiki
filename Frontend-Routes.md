# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


### Log out page

This page displays a redirect to the homepage 

* `POST /logout`
* `GET /`

## `/`

### Home Page

Prompts the user to log in (shows info on the site)

* `GET /`

## `/groups`

### Group List Page

This displays a list of groups that the user belongs to

* `GET /groups`

## `/groups/:id`

### Group Detail Page

This displays the group details and the group calendar

* `GET /groups/:id`

## `/groups/new`

### New Group Form Page

This displays a new group form

 * `POST /groups`

## `/groups/:id/edit`

### Edit Group Form Page

This displays a group form prefilled with 

*`PUT /groups/:id`

## `/event/:id`

### Event Details Page

This displays the details of a calendar event

* `GET /events/:id`
* `DELETE /events/:id`

## `/event/new`

### New Event Form Page

This displays a new event form

* `POST /events`

## `/event/:id/edit`

### Edit Event Form Page

This displays a prefilled event form

* `PUT /events/:id`

## `/chat`

### Chat Room Page

This displays the group chat room
