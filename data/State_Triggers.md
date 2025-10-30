[📋 Table of Contents](../toc.md)

---

# State Triggers

Maintaining state information is an important aspect of developing Web applications. Uniface provides state triggers to get and set state information, and to provide pre- and post-processing. 

Use the Pre and Post Request triggers of a Uniface Server startup shell for generic Proc code, to avoid duplicating code in each server page. However, they use dedicated server processes, which may not always be desired. 

The Get State and Set State triggers contain default code for maintaining state, although the code itself is different in DSPs and USPs.

Table 1. State Management Triggers Trigger |  Level |  Description  
---|---|---  
[Pre Request](Pre_Request.md "Trigger for handling generic processing that must be performed before activating a component operation in a web environment.") |  Application |  This trigger is fired each time a server page is activated via the Uniface Web Request Dispatcher (WRD). It is used for user authentication, by checking $user and $password.  You can also use it to restore any database connections, if necessary, and for debugging and logging. It allows global pre-processing to be centralized in a single trigger.   
[Post Request](Post_Request.md "Location for handling any global post processing.") |  Application |  This trigger is fired after the server page has finished processing. It is used to close database paths, record log information, and write the message frame contents to the $webinfo output buffer to aid program debugging.  It is only activated if the Pre Request trigger returns a positive value in $status.   
[Get State](Get_State.md "Location for handling component-specific preprocessing.") |  Component |  This trigger is fired when the server page is activated, before the Execute trigger is fired (which is before the browser displays the page). It is used to restore the state of a server page, either by retrieving previously stored state information contained in a cookie, or by retrieving this information from a database.  If the user context information does not conform to the requirements you have set (that is, if the Proc contained in the Get State trigger returns a negative status), the component operation is not activated.  
[Set State](Set_State.md "Location for handling component-specific postprocessing.") |  Component |  This trigger is fired when processing in a server page completes. It is used to store state information, so that the state of a component can be restored, allowing further processing to be handled by a subsequent request to this component.  The Set State trigger is fired before the Post Request trigger and before the instance of the component is deleted. It is the correct place to write Proc that is used to store user context information, that is, to write the current user context to a cookie or a database.   

**Related Information**  

[State Management Mechanisms](State_Management.md "The stateless nature of the HTTP protocol means that Uniface server pages are stateless and must explicitly implement state management using one or more of the available state management mechanisms.")