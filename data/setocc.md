[📋 Table of Contents](../toc.md)

---

# setocc

Make a specific occurrence the current occurrence. 

setocc Entity, OccurrenceNumber

## Parameters

  * Entityentity in which an occurrence is to be made current. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the name. It can also be "*", in which case all entities in the current instance are set to the occurrence specified. 

  * OccurrenceNumberposition of the new current occurrence; can be a constant, or a field (or indirect reference to a field), variable, or function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

## Return Values

Table 1. Values Returned in $status  Value  |  Meaning   
---|---  
<0  |  An error occurred. $procerror contains the exact error.   
>=0  |  Sequence number of the new current occurrence in Entity.   
  
Table 2. Values Commonly Returned by $procerror Following setocc Value  |  Error constant  |  Meaning   
---|---|---  
-1  |  <UGENERR_ERROR> |  An error occurred. Entity is the outer entity of a Record component.   
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1203 |  <UPROCERR_RANGE |  Value out of range. For example, OccurrenceNumber is greater than the number of occurrences of Entity  
  
## Use

Allowed in all Uniface component types.

## Description

The setocc statement makes current the occurrence of Entity that is identified by OccurrenceNumber. If  OccurrenceNumber  is :

  * <0last occurrence in the hitlist becomes current. This entails fetching all the occurrences in the hitlist. 

  * 0 or not specifiedcurrent occurrence is not changed. 

  * Between 1 and the current number of occurrences of Entity in the component, inclusiveindicated occurrence becomes current. 

  * Greater than the number of occurrences of Entity in the component$status is set to -1 and the current occurrence remains current. 

Using setocc to change the current occurrence causes the Occurrence Gets Focus trigger to be activated when the trigger containing the setocc completes. The Occurrence Gets Focus trigger is only activated once, though, for the occurrence that is active at the end of the trigger containing the setocc statement. 

setocc has an immediate effect on the value of $curocc. For example, a statement such as setocc $entname,$curocc+1 immediately increments the value of $curocc. 

The statement setocc "*",-1  does not return a total number of occurrences in $status, because the painted entities are not likely to have the same number of occurrences. 

![Caution icon](../images/caution_icon.jpg)Caution:

Be careful with statements such as setocc "*",-1, since they can have drastic effects when combined with statements like erase. Issuing an erase after a setocc "*",-1 removes all the data that matches the profile given by the user in the entities of the component. 

## Example: Giving Focus to the Last Occurrence in a Form

The following example uses setocc to find the last customer number used in the database: 

     ; trigger <Execute>
    ; fetch all occurrences into form
    
    retrieve
    setocc "CUSTOMER",-1
    message "Last customer is %%custnumber%%%."
    edit

## Example: Looping Through a Hitlist and Checking Occurrences 

The following example shows the use of the setocc statement to loop through a hitlist, checking that all occurrences have been entered by the user. 

     ; Trigger Accept from Form W_ENTR4
    
    $occ_num$ = 1
    repeat
       setocc "ENTRANT", $occ_num$
       if (DRIVER_ID.ENTRANT = 0)
          message/info/nobeep "Not all places have been filled. %\
          Please complete the grid or Cancel."
          return(-1)
       endif
       $occ_num$ = $occ_num$ + 1
    until ($occ_num$ > $totocc(ENTRANT))

**Related Information**  

[creocc](creocc.md "Creates an empty occurrence of the specified entity.")

[remocc](remocc.md "Mark an occurrence of the specified entity for deletion at the next store.")

[retrieve](retrieve.md "Activate the Read trigger for the first outermost entity and all related entities, or for a specific entity.")

[$curocc](curocc.md "Return the sequence number of the current occurrence in the hitlist.")

[$entname](entname.md "Return the name of the current entity or check for the existence of an entity in the component.")

[$totocc](totocc.md "Return the number of occurrences of an entity in the component.")