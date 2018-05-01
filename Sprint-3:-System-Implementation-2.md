## Sprint Title: 
System Implementation 2

#### Start Date
20/03/2018

#### End Date 
04/04/2018
***
## Sprint Risks
Falling behind schedule
***
 ## Sprint Backlog 
### Each use case is mentioned below with its corresponding tasks
* **Use cases 1, 2 and 3: Create event project, View event project details and Edit event project**. 
All use cases require the implementation of the event project view model and controller with the create, details, and edit actions; subsequently, each action's view is generated. This also includes the creation of the project schedule view model to be used as a partial view/ajax in the event project controller, and hence, generate the partial views. At the end of their implementation, users will be able to create new projects with their schedules, as well as manage them. In addition, Bootstrap tabs are used when displaying the project details.

* **Use case 8: Add client**. This use case requires the implementation of the client view model and client controller which includes the create, edit, delete, list, and details actions. Through generating their views, the user would be able to manage clients. 
***
## Sprint Retrospective
### What went well?
* Adding clients use case has been implemented fully as users are able to manage clients successfully.  
* Adding projects and viewing their details have been implemented as well but mainly their basic functions as there are other elements missing. 
* Editing projects use case is fully achieved.

### What did not go well?
* Changing the add schedule Ajax from the event project index view to the create view did not work as unexpected errors occurred and no time was left. 
* Showing the list of schedules created for a project in the project details was not successful as I was not able to integrate the schedule list in the details view. 

### How should you improve?
* Work on the project every day to not fall behind schedule, always anticipate errors and be patient when trying to resolve them. 
* To not focus on trivial elements of the application and rather the important ones. 
* Test all actions right away to ensure it is working properly.