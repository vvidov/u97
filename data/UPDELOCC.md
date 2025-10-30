[📋 Table of Contents](../toc.md)

---

# updelocc

Remove an occurrence of the specified entity from the hitlist. 

long updelocc (unsigned char* Entity, long Occnum);

## Parameters

  * Entityname of the entity. You can specify zero or an empty string to denote the current entity.

  * Occnumsequence number of the occurrence to be deleted. Specify -1 to remove the last occurrence in the hitlist, or zero to remove the current occurrence. 

## Return Values

Table 1. Values Returned by updelocc Value  |  Meaning   
---|---  
>0 |  The sequence number of the occurrence that became current after removing.   
-1  |  The occurrence could not be removed. Most likely causes: Occnum is out of range, or Entity does not exist, or it is not painted on the component.   
  
## Use

Library yrtl

## Description

updelocc removes the occurrence of entity having the sequence number Occnum. If Entity is zero or an empty string, the current entity is used. 

![Note icon](../images/note_icon.gif)Note: updelocc returns 1 even when the last occurrence has been removed, so you cannot use updelocc in a loop to remove all occurrences.

updelocc is equivalent to the Proc remocc statement, where you can find more information about the rules for removing occurrences.

    #include <h3gl.h>
    EXPORT void DELOCC ()
    {
    updelocc(0, 0); /* Revove current occurrence of current entity */
    }

**Related Information**  

[upaddocc](UPADDOCC.md "Create an empty occurrence of an entity.")

updisocc

upsetocc