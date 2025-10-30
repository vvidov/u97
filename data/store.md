[📋 Table of Contents](../toc.md)

---

# Store

Location for handling the processing that should occur after the structure editor function ^STORE is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| STOR  
Default Proc| udefault.xml The default Proc code contains the Proc statement store.  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Store trigger is activated by the structure editor function ^STORE. 

## Description

By default, the Store trigger contains the store statement with Proc code to check for any store errors. If the store operation was successful, it commits the stored data; otherwise, the changes are rolled back. 

The store statement activates the following triggers: 

  * Write or Write Up trigger of each occurrence that has been modified or newly entered. Unmodified occurrences are not stored. 

  * Delete or Delete Up trigger of each occurrence that has been removed. 

If you want to prevent the user from storing occurrences with certain values, you should put the checks in the Leave Field, Leave Modified Occurrence, or Leave Modified Key triggers. This approach allows the user to be informed about the error at the point of data entry, rather than later when the data is stored. The Write trigger is an alternative place for these checks, but is not recommended. 

**Proc**  

[delete](delete.md "Deletes the current occurrence from the database.")

write

**Triggers**  

[Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.")

[Delete Up](Delete_Up.md "Location for handling delete of occurrences in up entities; if an entity is painted as an up entity, removing occurrences from the database is only possible if the Delete Up trigger contains a delete statement.")

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

[Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.")

[Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)")

Write

Write Up