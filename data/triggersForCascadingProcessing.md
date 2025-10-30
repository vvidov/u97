[📋 Table of Contents](../toc.md)

---

# Triggers for Cascading Processing

Triggers for cascading processing are entity and field-level triggers that act as called subroutines when something happens on a higher level.

Triggers for cascading processing can be activated by a number of events. For example, the Read trigger is usually activated when the user tries to ^RETRIEVE data, but it is also activated when the structure editor needs to get entity occurrences that are not yet present into the component. 

The application user does not activate these triggers directly, but may initiate the processing sequence. For example, ^RETRIEVE can result in the field-level Decrypt trigger being activated, but the effect cascased from Retrieve to Read to Decrypt. 

Triggers for cascading processing should only be used for the purpose that their names suggest.For example, do _not_ try running another component from a Read trigger. 

Table 1. Triggers Activated by Cascading Processing Activating Event  |  For each relevant ...  |  Trigger   
---|---|---  
retrieve |  Occurrence  |  [Read](Read.md "Trigger for handling the processing that should fetch an occurrence from the database.")  
Field  |  [Decrypt](Decrypt.md "Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems.")  
Data is displayed  |  Field  |  [Format](Format.md "Activated before displaying or printing the field, and after Deformat.")  
Leave a field  |  Field  |  [Deformat](Deformat.md "Used for temporarily converting the format of data in a field from an external format into an internal format and making that reformatted data available for processing purposes.")  
Field  |  Validate Field (if field modified) and [Leave Field](LeaveField.md "Trigger that defines what happens after a user successfully leaves a field \(that is, after all data validation checks have completed without error\); a negative return value prevents the user leaving the field.")  
Key  |  Validate Key and [Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.")(if key field modified)   
Occurrence  |  Validate Occurrence and [Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)") (if any field modified)   
validate |  Field  |  Validate Field  
validateocc |  Key  |  Validate Key  
Occurrence  |  Validate Occurrence  
validatekey |  Field  |  Validate Field  
Key  |  Validate Key  
store |  Field  |  Validate Field  
Key  |  Validate Key  
Occurrence  |  Validate Occurrence  
Field  |  [Encrypt](Encrypt.md "Used to encrypt data in a field when writing to the database, so the developer can implement secure systems.")  
Occurrence  |  Write [Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.") [Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.") Write Up [Delete Up](Delete_Up.md "Location for handling delete of occurrences in up entities; if an entity is painted as an up entity, removing occurrences from the database is only possible if the Delete Up trigger contains a delete statement.")