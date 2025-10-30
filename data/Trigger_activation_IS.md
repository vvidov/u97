[📋 Table of Contents](../toc.md)

---

# Trigger Activation

Triggers can be activated by events originating from user actions (including structure editor functions), Proc statements, structure editor logic, and external events (such as asynchronous interrupts).

A Uniface application is event-driven, so when an event occurs, the corresponding trigger is activated. The trigger determines the subsequent action that occurs. If a trigger is not defined, it may have default behavior, and for some objects, default triggers are defined when the object is created.

Although some Proc statements can activate triggers, they are almost always contained in triggers that are activated by the structure editor.  For more information about individual triggers, see [Triggers: Standard](Triggers_IS.md "Standard triggers are containers for Proc code that is executed when the event associated with the trigger occurs."). 

Generally, a trigger associated with a structure editor function contains a Proc statement that implicitly activates other triggers. This can result in cascading processing. 

## Implicit Trigger Activation

Some events happen implicitly. For example, there are field-level triggers and entity-level triggers available for checking the integrity of modified data when the user modifies a field. These triggers are Leave Field, Leave Modified Key, and Leave Modified Occurrence. 

Imagine what happens if a user modifies a key field and attempts to store the data without actually leaving the field. Uniface activates the data validation triggers before attempting to write the modified data back to the database. Superficially, there are two actions: modify and store. Behind the scenes, Uniface starts processing many more associated events: 

  * Leave Field, a field-level event 

  * Leave Modified Key, an entity-level event 

  * Leave Modified Occurrence, an entity-level event 

  * Store, a form-level event 

  * Write (or Write Up), an entity-level event, for every occurrence of every entity in the form that needs updating in the database 

  * Encrypt, a field-level event, for every field stored in encrypted format in the database 

  * Delete (or Delete Up), an entity-level event, for every occurrence that has been removed 

Much of the processing in each trigger can be handled with single Proc instructions such as store, write and delete. If all triggers in the process complete successfully, the users data is correctly stored in the database. 

## Cascading Processing

Consider the processing initiated by the ^STORE structure editor function. 

![Cascading processing](../images/pl16d1.jpg)

The store statement activates the Write trigger, but only after the structure editor ^STORE function has eventually activated the Store trigger. The word _eventually_ is used because the data validation triggers (Validate Field, Validate Key and Validate Occurrence) and the event completion triggers (Leave Field, Leave Modified Key, and Leave Modified Occurrence) are activated before the Store trigger. 

If the store statement had been omitted from the Store trigger, the Write trigger is not activated. 

**Subtopics**

  * [Activation of Data Validation Triggers](Functions_that_activate_data_validation_triggers.md)  
Data validation triggers are activated in response to user actions and allow the developer to control what a user does to the data in fields in the form. 
  * [Trigger Activation and the Active Path](Processing_the_active_path_IS.md)  
At any point when the structure editor is running, there is an active path which describes where the active data is. The active path determines the context of a structure editor function, which in turn determines the type of data validation trigger activated. 
  * [Triggers Activated by Proc](Triggers_activated_by_Proc_statements_IS.md)  
All triggers that are not activated by structure editor functions are activated by Proc statements, with the exception of Asynch Interrupt triggers, which are activated by external events. 
  * [Activation of Non-Validation Triggers](Functions_that_activate_non_data_validation_triggers.md)  
Triggers that do not validate data are activated by structure editor functions.

**Related Information**  

[Structure Editor Functions that Change the Active Path](StructureEditorFunctionsAndActivePath.md "Structure editor functions such as ^FIRST, ^LAST, ^NEXT, or ^PREV can change the active path, as can ^STORE and ^ACCEPT.")

[store](store.md "Activate Validate triggers as required, then Write and Delete triggers for all occurrences marked as modified.")