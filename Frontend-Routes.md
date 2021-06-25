# User-facing routes

## `/whatsnext` and `/`

### Splash Page

This page shows our logo, description, and developer names. Along with a `sign-up/login`

## `/register`

### Sign up page

This page displays a sign-up form.

*  `GET /register`

*  `POST /register`

## `/demo`

### Demo page

This page displays the dashboard of a guest user for the app.

*  `GET /demo`

## `/login`

### Log in page

This page displays a log-in form.

*  `GET /login`

*  `POST /login`


## `/account`

### Logged in user account page

This page will display the logged-in user's account page. 

*  `GET /account`

## `/users`

### Search Field

This will return lists to your account page from the search text field

* `POST /users/:id/lists`

This will return tasks to your account page from the search text field

* `POST /users/:id/tasks`


## Bonus
*  `GET /account/search/taskTypeId`

