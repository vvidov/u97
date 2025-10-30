[📋 Table of Contents](../toc.md)

---

# remocc

Mark an occurrence of the specified entity for deletion at the next store. 

remocc Entity, OccurrenceNumber

## Parameters

  * Entityentity where an occurrence is to be removed. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the name. 

  * OccurrenceNumbersequence number (in the component) of the occurrence to be removed; can be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

## Return Values

Table 1. Values returned in $status following remocc Value  |  Meaning   
---|---  
<0  |  An error occurred. $procerror contains the exact error.   
>=0  |  Sequence number of the occurrence that became current after removing an occurrence.   
  
Table 2. Values commonly returned by $procerror following remocc Value  |  Error constant  |  Meaning   
---|---|---  
-1  |  <UGENERR_ERROR> |  An error occurred. Entity is the outer entity of a Record component.   
-1102  |  <UPROCERR_ENTITY> |  Entity is not a valid name or the entity is not painted on the component.   
-1203  |  <UPROCERR_RANGE> |  Value out of range. For example, OccurrenceNumber is greater than the number of occurrences of Entity.   
  
## Use

Allowed in all Uniface component types.

## Description

The remocc statement removes an occurrence of Entity from the component and _marks_ it for deletion from the database when the data is stored. The store command activates the Delete trigger of each database occurrence of an outer entity that was marked for removal, and for each of its Down entities. For more information, see [Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.").

The occurrence will be found if a retrieve/o is used; in this case, retrieve/o sets $status to 3. 

If OccurrenceNumber is: 

  * < 0, the last occurrence in the component structure is removed. 

  * 0, the current occurrence of Entity is removed (default). 

  * Greater than the number of occurrences of Entity, $status is set to -1 and no occurrence is removed. 

The behavior following remocc is governed by the location of the removed occurrence: 

  * If the removed occurrence is not the last occurrence, the _next_ occurrence is made active after a remocc. 

  * If the removed occurrence is the last occurrence, the _previous_ occurrence is made active after remocc. 

  * If the component contains only one occurrence, that occurrence is removed and a new, empty occurrence becomes the _current_ occurrence. 

If you want to filter out occurrences that you have retrieved but do not want to process, rather than using a remocc statement, you should use the discard statement or the u_where clause with the read statement. 

![Note icon](../images/note_icon.gif)Note:  The remocc statement sets the current entity, causing a change in the active path. This can result in the structure editor activating certain data validation triggers. 

## Example: Removing Occurrences 

The statements in the following example remove the current occurrence of the CUSTOMER entity if the INVAMOUNT field is less than or equal to 0: 

     ; trigger <Leave Modified Occurrence>
    
    if (INVAMOUNT <= 0)
       remocc "CUSTOMER", 0
       message "Customer with no debt removed."
    endif

**Related Information**  

[Data Validation](Data_validation1.md "Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.")

[creocc](creocc.md "Creates an empty occurrence of the specified entity.")

[delete](delete.md "Deletes the current occurrence from the database.")

[discard](discard.md "Remove one or more occurrences from the component and the hitlist.")

[erase](erase.md "Activate the Delete or Delete Up trigger for all occurrences in the component.")

[read](read_1.md "Fetch an occurrence of the hitlist.")

setocc

store

u_where

[$curocc](curocc.md "Return the sequence number of the current occurrence in the hitlist.")

[$entname](entname.md "Return the name of the current entity or check for the existence of an entity in the component.")

[$occdel](occdel.md "Return the removal status of an occurrence.")