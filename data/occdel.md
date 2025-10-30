[📋 Table of Contents](../toc.md)

---

# $occdel

Return the removal status of an occurrence. 

$occdel{(Entity)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. For example: If omitted, the current entity is used. 

## Return Values

$occdel is set to 1 if an occurrence is removed by the remocc Proc statement or the ^REM_OCC structure editor function.

Table 1. Values returned by $occdelValue  |  Meaning   
---|---  
1  |  Occurrence is marked for removal.   
0  |  Occurrence is not marked for removal.   
""  | Entity does not exist or is not painted on the component.   
  
## Use

Allowed only in the Delete trigger of components. 

## Description

The $occdel function is useful because an occurrence may be deleted without a user explicitly deleting this particular occurrence. Consider a one-to-many relationship, with a cascading delete, as shown in the following illustration: 

Figure 1. Outer and inner entities, with a cascading delete  
![Outer and inner entities, with a cascading delete](../images/outerinner.jpg)

If the first occurrence of entity B is removed (using the remocc command or ^REM_OCC structure editor function), and a store is performed, the Delete trigger is activated only in the first occurrence of entity B; in this trigger, $occdel returns 1 (occurrence will be removed). 

Now consider the following situation. The first occurrence of entity B is removed, the occurrence of entity A is removed, then a store is performed. The Delete trigger for the occurrence of entity A is activated, and $occdel returns 1, because this occurrence is deleted. The Delete trigger for the first occurrence of entity B is also activated, and $occdel returns 1, because this occurrence is also deleted. 

For the other occurrences in entity B (that is, those that have not been explicitly removed), the actions performed by Uniface are slightly different. The Delete trigger is activated for entity B only once. The occurrence number (given by $curocc) is NULL, and $occdel returns 0, as these other occurrences have not been explicitly deleted. 

Therefore, when there is a cascading delete, the Delete trigger of the inner entities will be activated once for each occurrence explicitly removed, then a final time for all other occurrences. 

**Related Information**  

erase

remocc

Remove Occurrence