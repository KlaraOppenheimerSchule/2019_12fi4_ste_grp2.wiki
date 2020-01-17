# The Backend API
The API Endpoints are reachable under the root  
`https://example.com/api`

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
`/user/:id/update/:token/:username/:passwordhash`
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
Returns the class object  
`/class/:id`
### List all Classes
Returns all available class objects  
`/class/all/:token`
### Create Class
Creates and returns a class object  
`/class/:token/:className`

## Student
Returns the student object  
`/student/:id`
### Create Student
Creates and returns a student object  
`/student/create/:token/:classId/:studentCount`
### Set Student Present Flag
Sets the present flag (flag=true/false)  
`/student/:id/present/:token/:flag`
### Get Student visited Checkpoints
Returns a list of all visited checkpoints of this student  
`/student/:id/visits`
### Get Student Class
Returns the class object the student belongs to  
`/student/:id/class`

## Statistics
### Top Students
Returns a size fixed list of the top students  
`/stats/top/student/:count`
### Top Classes
Returns a size fixed list of the top classes  
`/stats/top/class/:count`
### Student
Returns an ordered list of 3 students including the provided student in relation to other student scores  
`/stats/student/:studentId`
### Class
Returns an ordered list of 3 classes including the provided class in relation to other class scores  
`/stats/class/:classId`