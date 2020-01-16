# The Backend API
The API Endpoints are reachable under the root `apiurl.com/api`

## Checkpoint
Returns the checkpoint object
`/checkpoint/:id`
### List all Checkpoints
Returns all available checkpoint objects
`/checkpoint/all/:token`
### Create Checkpoint
Creates and returns a checkpoint object
`/checkpoint/:token/:name/:location/:userId/:score`
### Update Checkpoint
Updates and returns a checkpoint object
`/checkpoint/:id/:token/:name/:location/:userId/:score`
### Delete Checkpoint
Deletes a checkpoint object
`/checkpoint/:id/delete/:token`
### Visit Checkpoint
Adds a student to the visitors list of this checkpoint
`/checkpoint/:id/visit/:token/:studentId`
### List all Visitors
Returns a list of all visited students of this checkpoint
`/checkpoint/:id/visits`

## User
Returns the user object
`/user/:id`
### Create User
Creates and returns a user object
`/user/create/:token/:username/:passwordhash`
### Update User
Updates and returns a user object
`/user/:id/update/:token/:passwordhash`
### Delete User
Deletes a checkpoint object
`/user/:id/delete/:token`

## Session
### Create Session
Creates and returns a session object
`/session/create/:username/:passwordhash`
### Validate Session
Validates the session
`/session/:token/validate`
### Destroy Session
Deletes the session
`/session/:token/destroy`

## Class
`/class/:id`
Creates and returns a user object
### List all Classes
`/class/all/:token`
### Create Class
`/class/:token/:className`

## Student
`/student/:id`
### Create Student
`/student/create/:token/:classId/:studentCount`
### Set Student Present Flag
`/student/:id/present/:token/:flag`
### Get Student visited Checkpoints
`/student/:id/visits`
### Get Student Class
`/student/:id/class`

## Statistics
### Top Students
`/stats/top/student/:count`
### Top Classes
`/stats/top/class/:count`
### Student
`/stats/student/:studentId`
### Class
`/stats/class/:classId`