# Backend Routes

## 1. /users
* `POST /users` --> creates user
* `POST /users/login` --> logs the user in
* `POST /users/signup` --> signs up the user
* `GET  /users/id` --> for internal session info

## 2. /API
### /projects
* `POST /projects` --> create a project
* `GET  /projects` --> get batch of projects for splash page
* `GET  /projects/id` --> view a specific project
* `PUT  /projects/id` --> edit an existing project

### /pledges
* `POST /projects/id/pledges` --> initiates a pledge to a specific project
* `PUT  /projects/id/pledges` --> edits a user's existing pledge for a specific project
* `GET  /projects/id/pledges` --> returns all pledges for a specific project
* `GET  /users/id/pledges` --> returns the funding history of a specific user


# Frontend Routes
* `/` --> splash/home page
* `/login` --> log in form
* `/signup` --> sign up form
* `/profile` --> renders user's profile
* `/start` --> renders form to create/start a project
* `/<project-name>` --> renders the project's home page
* `/discover` --> renders the results from the search
