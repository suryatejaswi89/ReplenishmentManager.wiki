## Architecture
Considering maintainability and scalability, 3-tier architecture is chosen. A high level application flow will be as below.
```
UI Layer -> API Layer -> DB 
``` 
## Choosing the Database:
* noSQL database suits best for its ease to scale according to the application needs. Also, we do not completely know the nature of the data like what information a task can hold. So considering the semi structured data, choosing a noSQL db will be a good option.
* MongoDB has been used for storing the data for this application since it has a very good library in spring-data module.
* Database Schema
* Task can have following fields . 
    * id(unique primary key)
    * description
    * taskOwnerID
    * assigneeID
    * dateCreated
    * status
    * dateCompleted
    * inProgress timestamp
    * priority
    * estimate
    * weightage
    * isRecurring
    * frequency
    * timeSpentinCreatedStatus
    * timeSpentinStartedStatus

* User can have following fields.
    * id(unique)
    * fName
    * lName
    * designation

Some sample data has been created in MongoDB and verified if the schema works well for all scenarios.Following queries will be the building blocks for the application.

**Sample queries include:**

**Create a new task**
```
db.tasks.insert({description: 'Order the plastic cups', taskOwner: 'Teja', priority: 'high', estimate: '3 days', Assignee: 'tiru', status: 'to-do', })
```

**List all the tasks using from the table**
```
 db.tasks.find()
```

**List the tasks by status**
```
db.tasks.find({"status":"to-do"})
```

**List the tasks by taskID**
```
db.tasks.findOne(ObjectId("5b9b329e430a877cb0ea785a"))
```

**List the personalized tasks by an employee(where creator = assignee)**
```
db.tasks.find({$and:[{"taskOwner": "ObjectId(\"5b9bc06c430a877cb0ea785d\")"},{"Assignee":"ObjectId(\"5b9bc06c430a877cb0ea785d\")"}]}).pretty()
```

**Update a task**
```
db.tasks.update({'status':'in-progress'},{$set:{'status':'completed'}})
```

### Design and Implementation of API

*Next step is building the API using the Spring framework for all the scenarios.

**Scenario 1:**

Display sorted list of pending tasks

    *Sorted by first Status, second Rank
    *Rank should use an algorithm which weighs inputted priority against time estimated to perform the task

**Assumptions:**

The tasks which are in both created and started status are considered to be pending tasks. 

**Task Ranking algorithm(priority against estimate)**

*List all the pending tasks from the task lists.

*Rank has been calculated by weighing priority of the task against the estimated time.

**Priorities** 
 
**high** = 3, **medium** =2, **low** = 1 

*Estimation is always in number of days taken to complete the task.

the way i understood the priority is nothing but the value that will be derived from completing a task.
so by dividing value/number of days taken to complete the task will give the value we get for one day
weightage formula is weightage = ( priority/estimate ) 
The task with highest weightage will be prioritized.

### Scenario 2:

*User should have ability to track status for individual task
		o This status will be used to drive other features of app

*Implemented an API which takes the uniqueIdentifier for the task as an input and then returns its status.


### Scenario 3:

*Track time in each status after “Started” until “Finished”

**Assumptions:**

**Implementation:**

*For tracking the time in each status for a task, the following steps have been followed

*When ever the status is updated , the timestamp is collected and stored.

*Based on this when listing the task, the difference between the time stamps is calculated and saved as time spent in each status

*For example, the dateCreated is assigned when the task is created. When the status is changed to “STARTED” , the timestamp is collected and assigned to startedTimestamp. Then , the difference between these 2 timestamps give the time spent in created status.


**Scenario 4:**
	
*Recurring tasks should be duplicated based on recurrence frequency/schedule

**Assumptions:**

*End date for the recurring task is not considered which means task will be repeated based on the frequency forever.

*For simplicity of frequency calculation , monthly recurrence is provided as an option.

**Approach:**

*Every task has a indicator to indicate a recurring task

*if recurring event is true, recurring details will be captured.

*The recurring details include recurring frequency(monthly)

*when the task status is changed to finished, a new task is created with a creation date calculated from the start date of this event and recurring frequency.

*One important design choice made here is that all of the recurring tasks are not created upfront. Next recurring task is created only when current recurring task status is updated to “COMPLETED”. 

**Assumptions:**

    *Any task can have any status from  the following
 
        *Created
        *Started
        *completed 

The status of the task can only be changed from created → started→ completed.

*If the isRecurring condition for any task is true, the recurring task is created only when its status is updated as “COMPLETED”

*Pending tasks include both created and started tasks which have not been completed.

*When ever the task status is changed, the timestamp is captured and stored.

*A task can be created by individual and added to his personalised tasks by keeping the taskOnwerID and assigneeID as same.
