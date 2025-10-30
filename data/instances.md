[📋 Table of Contents](../toc.md)

---

# $instances

Return a list of instances that belong to a specified component. 

$instances{({ComponentName}{,Filter})}

## Parameters

  * ComponentNamename of a component; if it is not specified, or is an empty string (""), a list of instances that belong to the current component is returned. 

  * Filterspecifies that all instances in the current transaction be returned; valid values are an empty string ("") or "IN_CURRENT_TRANS".

If no arguments are specified, the instances of the current component are returned.

## Return Values

  * Indexed list of instances belonging to the specified component. 

  * Empty string ("") if no instances are found.

## Use

Allowed in all Uniface component types.

## Example: Activating all Instances of an Entity Service 

The following example activates all instances of the entity service defined for ENT1: 

     $ObjSvc$ = $entinfo(ENT1, "OBJECTSERVICE")
    if ($ObjSvc$)
       $ObjSvcInstance$ = $instances($ObjSvc$,"")
       if (!$status)
          activate $ObjSvcInstance$.MyOperation()
       endif
    endif

## Example: Listing Instances 

The following example provides a message with a list of all instances of MyService: 

     $instlist$ = $instances("MyService", "") 
    message "The instances of MyService are %%$instlist$"