[📋 Table of Contents](../toc.md)

---

# Define Component Entity Trigger Updates

Define global updates for the Proc code in component entity triggers. 

Select the triggers you want to modify and enter the Proc code for the trigger in the adjacent field. If you select a trigger and do not enter Proc code, all instances of the trigger will be cleared when applied.

![Caution icon](../images/caution_icon.jpg)Caution:

The updates are applied to all entities retrieved in the Global Updates form. Changes you make can significantly alter the behavior of your application. Once changes have been applied and saved, they cannot be revoked.

## Fields

Table 1. Entity-Level TriggersTrigger | Description  
---|---  
[Defines](Defines.md "The Defines trigger is the placeholder for the definition of constants.") | Define component constants.   
[Add/Insert Occurrence](AddInsertOccurrence.md "For handling a users request to add or insert a new occurrence of the entity in a form.") | Handle a users request to add or insert a new occurrence of the entity in a form.   
[Remove Occurrence](RemoveOccurrence.md "Location for handling the processing that should occur after the structure editor function ^REM_OCC is activated.") | Handle the processing that should occur after an occurrence is removed (using ^REM_OCC).   
[Occurrence Gets Focus](OccurrenceGetsFocus.md "Location for handling the processing that should occur after an occurrence gets focus.") | Handle the processing that should occur after an occurrence gets focus.   
[Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)") | Handle processing after the user repositions the cursor to another occurrence after modifying the original occurrence.   
Validate Key | Handle procedural key validation.  
[Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.") | Handle the processing that should occur after a key of an occurrence is modified.   
[Detail (Entity)](Detail_entity_level.md "Location for reacting to ^DETAIL structure editor function, entity level.") | Define behavior reacting to ^DETAIL structure editor function, entity level.   
[Read](Read.md "Trigger for handling the processing that should fetch an occurrence from the database.") | Handle the processing that should fetch an occurrence from the database.   
Write | Handle the processing that should write an occurrence to the database.   
[Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.") | Handle the removal of occurrences marked for deletion when writing updates to the database.   
[Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.") | Handle cautious or optimistic locking when modifying or writing a database occurrence; location for lock statement and associated logic.   
Write Up | Handle the processing that should write an occurrence of an up entity to the database.   
[Delete Up](Delete_Up.md "Location for handling delete of occurrences in up entities; if an entity is painted as an up entity, removing occurrences from the database is only possible if the Delete Up trigger contains a delete statement.") | Handle thje deletion of occurrences in up entities; if an entity is painted as an up entity, removing occurrences from the database is only possible if the Delete Up trigger contains a delete statement.   
[On Error (Entity)](OnError.md "Location for handling entity-level errors.") | Handle entity-level errors.  
[Help (Entity)](Help.md "Location for reacting to user's request for online help, entity level.") | React to user's request for online help.   
[Menu (Entity)](Menu3.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.") | Handle the processing that should occur after the structure editor function ^MENU is activated.   
[Local Proc Modules, entity level](LocalProcModules2.md "Location for defining entity-level Proc modules.") | Define entity-level Proc modules.   
[Occurrence Operations](Occurrence_Operations.md "Location for defining entity occurrence operations.") | Define entity occurrence operations.   
[Collection Operations](Collection_Operations.md "Location for defining entity-level Proc operations.") | Define entity collection operations.   
[Pre Load Occurrence](Pre_Load_Occurrence.md "Process an occurrence before it is loaded from an XML stream into a component.") | Process an occurrence before it is loaded from an XML stream into a component.   
[Post Load Occurrence](Post_Load_Occurrence.md "Process an occurrence after it is loaded from an XML stream into a component.") | Process an occurrence after it is loaded from an XML stream into a component.   
[Pre Save Occurrence](Pre_Save_Occurrence.md "Process an occurrence before it is saved from a component into an XML stream.") | Process an occurrence before it is saved from a component into an XML stream.  
[Post Save Occurrence](Post_Save_Occurrence.md "Process an occurrence after it is saved from a component into an XML stream.") | Process an occurrence after it is saved from a component into an XML stream.   
  
## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")