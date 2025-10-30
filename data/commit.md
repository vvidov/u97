[📋 Table of Contents](../toc.md)

---

# commit

Commit a transaction to a DBMS or path. 

commit {"PathString"} 

## Parameters

PathStringa string constant that contains the required path name: 

  * If PathString does not start with a dollar sign ($), the argument is assumed to be a DBMS (driver path) defined in the application model. Modifications to all entities assigned to that DBMS are committed. In this case, the model definition determines which entities are committed. 

  * If PathString starts with a dollar sign, the argument is assumed to be a path name. Modifications to all entities accessed through that path are committed. In this case, assignments determine which entities are committed. 

  * If PathString is omitted, all pending updates for all databases used in the transaction are written (committed) and all locked occurrences are unlocked. 

## Return Values

Table 1. Values returned by commit in $status  Value  |  Meaning   
---|---  
0  |  The data was successfully committed.   
-3  |  Exceptional I/O error (hardware or software).   
-9  |  An attempt to open a DBMS failed because the maximum number of DBMS logons has already been reached.   
-16  |  Network error: unknown.   
  
Table 2. Values commonly returned by $procerror following commit Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> )  |  Errors during network I/O.   
-1107  |  <UPROCERR_PATH> |  The path name is not correct or the path does not exist, for example, no assignment is found for the path.   
  
## Use

Allowed in all Uniface component types.

## Description

If a target DBMS does not support database locking, the commit statement is ignored. For information about your DBMS, see the appropriate DBMS Driver Guide. 

To avoid currency problems, add a commit (or rollback) statement at the highest level of the component 'tree' for the current transaction, unless the component has the property Keep Data in Memory selected. In this case, you should use commit at that level. 

The following example shows the use of the commit statement: 

    ; trigger: Store
    
    call CENSTORE
    return ($status)

    entry CENSTORE
    store
    if ($status < 0)
       message "Store error!"
       rollback
    else
       message "Store complete."
       commit
       if ($status < 0)
          message "Commit error, rollback performed."
          rollback
       endif
    endif
    end

## Example: Committing DEF versus $DEF

Consider the application model MYMODEL. In the model definitions of MYMODEL, all entities are assigned to the default DBMS. At run time, assignments are used to redirect the entity FRODO to another DBMS: 

    $DEF = $ORA
    FRODO.MYMODEL = $SYB

If the following commit statement is used, _all_ entities in MYMODEL (which are assigned to the default DBMS) are committed: 

    commit "DEF"

If the following commit statement is used, all entities except FRODO are committed: 

    ; commit all entities of MYMODEL except FRODO
    commit "$DEF"

**Related Information**  

Transaction Control

rollback