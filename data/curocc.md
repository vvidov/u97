[📋 Table of Contents](../toc.md)

---

# $curocc

Return the sequence number of the current occurrence in the hitlist. 

$curocc {(Entity)} 

## Parameters

_Entity_ name of the entity; can be a string, or field, variable, function, or parameter that evaluates to a string that contains the name of an entity. If omitted, the current entity is used. 

## Return Values

  * Sequence number in the hitlist of the current occurrence. 

  * Empty string (""), if an error occurred, in which case $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $curocc Value  |  Error constant  |  Meaning   
---|---|---  
-1102  |  UPROCERR_ENTITY |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The following events affect the value of $curocc: 

Table 2. Events that change $curocc Event  |  Action  |  Discussion   
---|---|---  
discard |  No change.  |  If there is an occurrence following the discarded occurrence.   
Subtracts 1 from $curocc.  |  If there is no occurrence following the discarded occurrence.   
retrieve |  Sets $curocc to 1.  |    
setocc |  Sets $curocc to specified occurrence.  |    
^ADD_OCC  |  Adds 1 to $curocc.  | $totocc is increased by 1.   
^INS_OCC  |  No change.  | $totocc is increased by 1.   
^NEXT_OCC  |  Adds 1 to $curocc.  |  If there is a next occurrence present in the component.   
No change.  |  If there is no next occurrence.   
^PREV_OCC  |  Subtracts 1 from $curocc.  |  If there is a previous occurrence present in the component.   
 |  No change.  |  If there is no previous occurrence.   
  
The following example shows Proc code in an Occurrence Gets Focus trigger which uses $curocc and $totocc to show the user the position of the current occurrence in relation to other occurrences in the component structure: 

    ; trigger: Occurrence Gets Focus
    
    message "Number %%$curocc of %%$totocc"

**Related Information**  

creocc

remocc

setocc

$dbocc

$totocc