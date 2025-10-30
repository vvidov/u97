[📋 Table of Contents](../toc.md)

---

# Write Up

Location for handling the processing that should write an occurrence of an up entity to the database.

Characteristic | Description  
---|---  
Trigger abbreviation| WRUP  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than zero, database I/O is terminated; no further triggers are activated for the current I/O request.   
  
## Trigger Activation

The Write Up trigger is activated during the processing of a Proc statement store for each database occurrence of an up entity. The activation occurs only when the occurrence is a database occurrence that has been modified or created (either by the user or by Proc code), except in the following cases: 

  * The form was run with the /query or /display switch. 

  * The component is defined as behavior Limited. 

  * The entity is defined with Locking as No Updates. 

## Description

This trigger is activated by the ^STORE function for a foreign entity painted inside another entity, if the foreign entity has been modified. 

By default, the Write Up trigger is empty, meaning that any modifications are not stored. 

![Caution icon](../images/caution_icon.jpg)Caution:

Placing a write statement in the Write Up trigger can have serious implications for database integrity if the DBMS in use does not support referential integrity. DBMSs which cannot handle referential integrity constraints (that is, Uniface does it for them) could modify a foreign occurrence while related occurrences still depend on the original value. Uniface does not carry out the constraint check in this case, because of your coding. 

DBMSs which do support referential integrity constraints return store errors if they detect constraint violations which are tolerated by Uniface. This is especially likely to happen if compiling the form returns a warning message indicating that an entity needed for integrity control has not been painted. 

If the Write Up trigger of an up entity contains Proc code, the Lock trigger of this entity is activated when the user modifies the up entity. Uniface takes care of key transportation. 

**Related Information**  

[lock](lock.md "Lock the current occurrence in the database.")

[Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.")

[Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")

[Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.")

[Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)")

[Store](Store.md "Location for handling the processing that should occur after the structure editor function ^STORE is activated.")

Write