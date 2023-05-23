# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Groups

* As a logged in user that is part of a group, I want to be able easily find all the groups I'm in, in one place, and also see the details of each of those groups
  * While on any page of the site I want to be able to go to that list
  * While in a group detail page I want to be able to see the group name, description, members and calendar
  * I also want to be able to search for groups by their name

* As a logged out user, I should be able to see the names of each group but not the full details
  * When logged out I should be redirected to the home page

### New Group Form

* As a logged in user, I should be able to create a new group from the navigation bar in any page
  * I should be able to enter a group name and description.
  * If I input any invalid info into the form I should be notified so that I can fix them before submitting

### Edit Group Form

* As a logged in user that is part of a group, I should be able to edit that group from the group list or group detail page
  * The group name and description should be prefilled with the original information ready for me to make changes
  * If I input any invalid info into the form I should be notified so that I can fix them before submitting

### Delete Group Modal

* As a logged in user that is part of a group, when I click delete from either the group list or group detail page a confirmation modal should pop.

## Events

* As a logged in user that is part of a group, I want to be able to go to that group's detail page and view all events in the calendar as well create, edit, and delete events I own

### New Event Form

* As a logged in user that is part of a group, I should be able to create a new event from the calendar on that group's details page
  * I should be able to enter a start and end date/time and description.
  * If I input any invalid info into the form I should be notified so that I can fix them before submitting

### Edit Event Form

* As a logged in user that is part of a group, I should be able to edit an event from the calendar on that group's details page or the event details page
  * The start/end date/time and the description should already be filled with the original information ready to be edited
  * I should be able to enter a start and end date/time and description.
  * If I input any invalid info into the form I should be notified so that I can fix them before submitting

### Delete Event Modal

* As a logged in user that is part of a group, when I click delete from either the calendar or event detail page a confirmation modal should pop.

## Chat

* As a logged in user that is part of a group, I want to be able to send messages to and receive messages from members of the group that I am currently viewing