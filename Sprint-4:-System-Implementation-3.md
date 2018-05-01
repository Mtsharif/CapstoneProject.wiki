## Sprint Title: 
System Implementation 3

#### Start Date
03/04/2018

#### End Date 
18/04/2018
***
## Sprint Risks
* Not completing all features and use cases.
* Not finishing the user interface
***
 ## Sprint Backlog 
### Each use case is mentioned below with its corresponding tasks
* **Use cases 4, 5, 10, 24, 13, 14: Add event report, Add 3D model, Add presentation, Add event report template,  and Edit event project**. 
The implementation of separate view models is required for each use case to be used in the event project controller as partial views. All use cases have the actions of posting and getting, for example, a user would upload a presentation and then get it in the same view. Hence, at the end of their implementation, users will be able to see each use case in a separate tab in the event project details view and be able to add each item regarding a specific project and view it. 

* **Use cases 13 and 14: Add quotation and Add invoice**. 
Both use cases are represented in the document model, thus a document view model is created to be used in the event project controller as partial views to post and get the documents in another tab in the event project details view. Thus, by implementing the partial views, users will be able to add and view quotations and invoices related to a specific project. 
 
* **Use cases 16 and 17: Approve documents and Give feedback**. 
Both use cases are related to the document model as quotations and invoices are required to be approved by the CEO of the organization. To achieve these use cases, the document controller is created and an approval and feedback partial view is added in it. Thus, the partial view is generated and included in the document partial view. By the end of the implementation, the user will be able to open the document tab in the event project details and add an approval and give feedback to the selected quotation or invoice, and so the other user will be able to view the approval details. 

* **Use cases 18 and 20: View ushers and Assign ushers**. 
Use case 18 is already implemented in sprint 2, thus, only an authorization was added in the index and details view of the usher allowing the production employees to view the ushers available. Use case 20 required the generation of the usher appointed view model and controller; the actions of assigning, editing, and deleting ushers were added. Hence, users will be able too assign different ushers to different event projects and have the ability to edit or delete the assignment, and other users will be able to view the assigned ushers so they can contact them for the event. 

* **Use cases 15: Distribute tasks**. 
This use case required the implementation of the task assignment view model and controller. The controller includes the assign, edit, and delete actions, and accordingly, their views are generated. By the end of the implementation, users will be able to assign tasks to different employees for an event project. 

***
## Sprint Retrospective
### What went well?
* Adding the partial views and Ajax for use cases 4, 5, 10, 24, 13 and 14 in the event project details tab.
* Creating the approval and feedback in the document partial view has been implemented. 
* Viewing ushers was successfully implemented by the addition of the authorization.
* Assigning ushers actions was achieved as a link in the event project index view.
* Distributing tasks was implemented as well as a link in the event project index view. 

### What did not go well?
* After the creating of the partial views and Ajax of the use cases 4, 5, 10, 24, 13 and 14, problems occurred regarding the addition of uploading all use cases as files. Thus, these use cases were not fully achieved and functioning as they are supposed to. 
* The approval and feedback use cases' main functionalities was successfully implemented, however difficulties were faced regarding returning the view from the approval details back to the event project details view as it was included inside the document partial view in the event project details view. 
* For the assigning ushers and distributing tasks use cases, I was trying to implement them as partial views and using Ajax in an event project details tab, however, after spending a lot of time trying, it was not successful, thus, they were created as links. 
* Showing the list of ushers assigned and task distributed to a specific event project in the event project details view were not implemented successfully. 
* Styling the user interface consumed a lot of time due to the process of understanding its concept and writing code that was not showing its effect when running the application.

### How should you improve?
* When an error occurs, work on other things such as the UI until a solution comes to mind. 
* Conduct all validations and UI elements such as placeholders during the creation of the views.