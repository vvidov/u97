[📋 Table of Contents](../toc.md)

---

# Write

Location for handling the processing that should write an occurrence to the database.

Characteristic | Description  
---|---  
Trigger abbreviation| WRIT  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than zero, database I/O is terminated; no further triggers are activated for the current I/O request.   
  
## Trigger Activation

The Write trigger is activated (during the processing of a Proc statement store) for each database occurrence, if that occurrence has been modified or created (either by the user or by Proc code), except in the following cases: 

  * The form was run with the /query or /display switch. 

  * The component is defined with behavior Limited. 

  * The entity is defined with Locking as No Updates. 

  * The entity is defined as not present in the database. 

  * The entity is an up entity. (The Write Up trigger is activated in this case.) 

The Write trigger of an outer entity is always activated before the Write or Write Up trigger of any inner entity. 

## Description

This trigger is used to specify the processing that should be done when an occurrence is changed or when it is added to the database. The modification status of the occurrence is available by way of the Proc function $occmod. 

This trigger is activated only for non-foreign entities, that is, for down relationships. (If an entity is painted as foreign, the Write Up trigger is activated instead; see this trigger for more information.) 

If the Write trigger contains only a single write statement, at run time Uniface carries out the write action without invoking the Proc interpreter (except when the debugger is active). This feature improves performance. 

**Related Information**  

[lock](lock.md "Lock the current occurrence in the database.")

[Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.")

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

[Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.")

[Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)")

[Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.")

[Store](Store.md "Location for handling the processing that should occur after the structure editor function ^STORE is activated.")

[Write Up](WriteUp.md "Location for handling the processing that should write an occurrence of an up entity to the database.")