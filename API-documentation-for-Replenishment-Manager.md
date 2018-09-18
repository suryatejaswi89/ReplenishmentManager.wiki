
## 1.GET /tasks/
**Request:**

**Path parameters:** no parameters are required

**Query parameters:** no query parameters required

**Reponse:**

**HTTP status codes:**

**200** - successfully returned the list of tasks

**503** - db connection error

**Response model:** 
```
[{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}]
```

### 2. POST /createTask

**Request uri :** /createTask

**Headers :** content-type - application/json

**RequestBody : **

description- String describing the task
taskOwnerID - String identifier of the user creating the task
AssigneeID - String  identifier of the user to whom task is assigned
Status - String status of the task created
date created - Date  date when the task is created
Priority - integer value showing priority level of the task
Estimate - integer value showing number of days estimated to complete the task

**Path Parameters: **  not required

**Query parameters:** not required

**Reponse:**

**HTTP status codes**

**200 **- successfully returned the list of tasks
**503** - db connection error

**Response -model :** 
```
{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}
```

### 3. GET /{status}/

**Request uri :** /{status}/

**Headers :** content-type - application/json

**Path Parameter :**

	Status : String value which is used to find all the tasks with that status in the db.

**Reponse:**

**HTTP status codes**

**200 **- successfully returned the list of tasks

**503** - db connection error
**Response -model **: 
```
[{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}]
```


### 4. GET /pendingtasks/

This request is for listing all the pending tasks(task with status created and started) in the db. This will return a list of tasks along with the http status messages.

**Request uri :** /pendingtasks/

**Headers :** content-type - application/json

**Path Parameter :** not required

**Reponse:**

**HTTP status codes**

**200** - successfully returned the list of tasks

**503** - db connection error

**Response -model :** 
```
[{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}]
```


### 5. GET "/tasks/{id}/"

This method takes a unique task identifier as an input path parameter and uses it to find the specific task with that id in the db

**Request uri :** /tasks/uniqueIdentifier/

**Headers :** content-type - application/json

**Path Parameter :** uniqueIdentifier (String which is used to find the specific task in db)

**Reponse:**

**HTTP status codes**

**200 **- successfully returned the list of tasks

**503** - db connection error

**Response -model :** 
```
{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}
```

### 6. GET /createdByUser/{name}/

This request if for returning the tasks created by that particular user. The name string is used to find the userID and then this is used to find list of tasks where the taskOwnerID is same as the userID.

**Request uri :** /createdByUser/username/

**Headers :** content-type - application/json

**Path Parameter :** username (String which is used to find the task created by the user)

**Reponse:**

**HTTP status codes**

**200** - successfully returned the list of tasks

**503** - db connection error

**Response -model : **
```
[{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}]
```

### 7. GET /assignedToUser/{name}/

This request if for returning the tasks assigned to that particular user. The name string is used to find the userID and then this is used to find list of tasks where the taskOwnerID is same as the userID.

**Request uri :** /assignedToUser/username/

**Headers :** content-type - application/json

**Path Parameter :** username (String which is used to find the task created by the user)

**Reponse:**

**HTTP status codes**

**200** - successfully returned the list of tasks

**503 **- db connection error

**Response -model : **
```
{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}
```


### 8. PUT /updateStatus/{id}/{status}/

This request is to find the task with the given task id and update its status to the status given as path parameter. If the status of a task is being updated to “COMPLETED” then it checks if that task is recurring task. If yes then it initiates the creation of a recurring task with all the fields set.It the status of the task is being updated as “STARTED” or “COMPLETED” not a recurring task then it returns the task with the updated status.

**Request uri : **/updateStatus/uniqueIdentifier/status/

**Headers : **content-type - application/json

**Path Parameter :** 

Id : uniqueidentifier for task to fetch it from db
Status: string to which the current status of task should be updated.

**Reponse:**
HTTP status codes
200 - successfully returned the list of tasks
503 - db connection error

**Response -model :** returns task with updated status in JSON format
```
{
    "taskID": "5b9eb5369e5866497ad502d3",
    "description": "check inventory for plastic cups",
    "taskOwnerID": "5b9d2bd0173edc52dfedadec",
    "assigneeID": "5b9eb51d9e5866497ad502d2",
    "dateCreated": "2018-09-15",
    "status": "CREATED",
    "priority": 3,
    "estimate": 1,
    "weightage": 3000,
    "dateCompleted": null,
    "dateStarted": null,
    "timeinCreatedstatus": 0,
    "timeInDateStartedstatus": 0,
    "recurringTask": false,
    "frequency": 0
}
```

### 9. DELETE /deletetask/{id}/

This request will take the id as a parameter and use it to find the task in the db.If it finds the task, the task will be deleted and a success string message is returned. Other wise “task not found” message is returned. If it is not able to connect to db then it throws a service_unaivalable exception

**Request uri :** /delete/uniqueIdentifier/

**Headers : **content-type - application/json

**Path Parameter :** 

Id : uniqueidentifier for task to fetch it from db

**Reponse:**

**HTTP status codes**

**200** - successfully returned the list of tasks

**503 **- db connection error

**Response - model :** A message in string format.


### 10. POST /createUser/

**Request uri :** /createTask

This request is when a user needs to be created and added to db.
 
**Headers :** content-type - application/json

**RequestBody : **

fName-  String describing firstname of the user

lName - String describing firstname of the user

designation - String describing the designation of the user

**Path Parameters:**   not required

**Query parameters:** not required

**Reponse:**

**HTTP status codes**

**200 **- successfully returned the list of tasks

**503** - db connection error

**Response Model :** Created user is given in the json format
```
{	
	“_id” : Objectid:(“5b9d2bd0173edc52dfedadec”),
	"fName" : "blair",
	"lName" : "waldorf",
	"designation" : "associate"
	
}
```






















