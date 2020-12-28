# Backend Routes

## /users
* POST /users --> creates user
* GET  /users/id --> for internal session info

## /API
### /projects
* POST /projects --> create a project
* GET /projects --> get batch of projects for splash page
* GET /projects/id --> view a specific project
* PATCH /projects/id --> edit an existing project

### /funding
* POST /projects/id/funding --> initiates a pledge to a specific project
* PATCH /projects/id/funding --> edits a user's existing pledge for a specific project
* GET /users/id/funding --> returns the funding history of a specific user

