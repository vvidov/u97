[📋 Table of Contents](../toc.md)

---

# Define Component Trigger Updates

Define global updates for the Proc code in component triggers. 

Select the triggers you want to modify and enter the Proc code for the trigger in the adjacent field. If you select a trigger and do not enter Proc code, all instances of the trigger will be cleared when applied.

![Caution icon](../images/caution_icon.jpg)Caution:

The updates are applied to all entities retrieved in the Global Updates form. Changes you make can significantly alter the behavior of your application. Once changes have been applied and saved, they cannot be revoked.

## Fields

Table 1. Component-Level TrigggersTrigger | Description  
---|---  
[Execute](Execute.md "Location for implementing the Exec operation, which is the default operation for the activate statement.") | Location for the EXEC operation used to activate the component.  
[Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.") | Handle the processing that should occur during an Accept request.   
[Quit](Quit.md "Location for handling processing that should occur during a Quit request.") | Handle the processing that should occur during a Quit request invoked by the structure editor function ^QUIT (forms only) or activation of the QUIT operation.   
[Retrieve](Retrieve.md "Location for handling the processing that should occur after the structure editor function ^RETRIEVE is activated.") | Handle the processing that should occur after the structure editor function ^RETRIEVE is activated.  
[Store](Store.md "Location for handling the processing that should occur after the structure editor function ^STORE is activated.") | Handle the processing that should occur after the structure editor function ^STORE is activated.   
[Clear](Clear.md "The Clear trigger allows the developer to react to the user's request to start over with a clean form.") | Process the user's request to start over with a clean form.   
[Erase](Erase.md "Used for deleting all occurrences currently in the component, both in the external structure, and in the database. This is a very dangerous triggeruse it with extreme care!") | Process the deeltion of all occurrences currently in the component both in the external structure and in the database.  ![Note icon](../images/note_icon.gif)Note: Very dangerous trigger. Use with extreme care.   
[Print](Print.md "Location for handling the processing that should occur after the structure editor function ^PRINT is activated.") | Handle the processing that should occur after the structure editor function ^PRINT is activated.   
[Retrieve Sequential](RetrieveSequential.md "Location for handling the processing that should occur after the structure editor function ^RETRIEVE_SEQ is activated.") | Handle the processing that should occur after the structure editor function ^RETRIEVE_SEQ is activated.   
[Asynchronous Interrupt (Component)](AsynchronousInterrupt2.md "Location for handling, at the component level, asynchronous interrupts that come from outside the application.") | Handle asynchronous interrupts that come from outside the application.   
[User Key (Component)](UserKey2.md "Component-level trigger for handling the processing that should occur after a user-defined key is activated.") | Handle the processing that should occur after the structure editor function ^USER_KEY is activated.   
[Menu (Component)](Menu2.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.") | Handle the processing that should occur after the structure editor function ^MENU is activated.   
[Pulldown (Component)](Pulldown2.md "Location for handling the processing that should occur after the structure editor function ^PULLDOWN is activated.") | Handle the processing that should occur after the structure editor function ^PULLDOWN is activated.   
[Local Proc Modules, component level](LocalProcModules.md "Location for defining component-level Proc modules.") | Define component-level Proc modules.  
  
## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")