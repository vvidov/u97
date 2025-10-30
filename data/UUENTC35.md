[📋 Table of Contents](../toc.md)

---

# Entity Triggers

Enter or modify Proc code in the triggers for the current entity. 

![Note icon](../images/note_icon.gif)Note:  Any changes you make with the Global Updates function can significantly alter the behavior of your application. 

## Triggers

  * [Add/Insert Occurrence](AddInsertOccurrence.md "For handling a users request to add or insert a new occurrence of the entity in a form.")

  * [Remove Occurrence](RemoveOccurrence.md "Location for handling the processing that should occur after the structure editor function ^REM_OCC is activated.")

  * [Occurrence Gets Focus](OccurrenceGetsFocus.md "Location for handling the processing that should occur after an occurrence gets focus.")

  * [Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)")

  * [Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.")

  * [Detail (Entity)](Detail_entity_level.md "Location for reacting to ^DETAIL structure editor function, entity level.")

  * [Read](Read.md "Trigger for handling the processing that should fetch an occurrence from the database.")

  * Write

  * [Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.")

  * [On Error (Entity)](OnError.md "Location for handling entity-level errors.")

  * [Help (Entity)](Help.md "Location for reacting to user's request for online help, entity level.")

  * [Delete Up](Delete_Up.md "Location for handling delete of occurrences in up entities; if an entity is painted as an up entity, removing occurrences from the database is only possible if the Delete Up trigger contains a delete statement.")

  * Write Up

  * [Menu (Entity)](Menu3.md "Location for handling the processing that should occur after the structure editor function ^MENU is activated.")

  * [Local Proc Modules, entity level](LocalProcModules2.md "Location for defining entity-level Proc modules.")