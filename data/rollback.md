[📋 Table of Contents](../toc.md)

---

# rollback

Undo the transaction (if supported by DBMS). 

rollback {"PathString"} 

## Parameters

PathStringstring constant that contains the required path name: 

  * If PathString starts with a dollar sign ($), the argument is assumed to be a path name. Updates to all entities accessed through that path are rolled back. In this case, assignments determine which entities are rolled back. 

  * Otherwise, the argument is assumed to be a DBMS (driver path) defined in the application model. Updates to all entities assigned to that DBMS are rolled back. In this case, the model definition determines which entities are rolled back. 

If PathString is omitted, all updates made by the transaction to all DBMSs are rolled back. If the target DBMS does not support rollback, this statement is ignored. 

## Return Values

Table 1. Values returned by rollback in $status  Value  |  Meaning   
---|---  
0  |  Data was successfully rolled back.   
< 0  |  An error occurred. $procerror contains the exact error.   
-3  |  Exceptional I/O error (hardware or software).   
-9  |  An attempt to open a DBMS failed because the maximum number of DBMS logons has already been reached.   
-16  |  Network error: unknown.   
  
Table 2. Values commonly returned by $procerror following rollback Value  |  Error constant  |  Meaning   
---|---|---  
 |  <UIOSERR_*> (-2 through -12)  |  Errors during database I/O.   
 |  <UNETERR_*> (-16 through -30)  |  Errors during network I/O.   
-1107  |  <UPROCERR_PATH> |  The path name is not correct or the path does not exist, for example, no assignment is found for the path.   
  
## Use

Allowed in all Uniface component types.

## Description

The rollback statement undoes all updates to the database made since the last commit or rollback was issued (or since the application started or the path was opened), and unlocks all occurrences. 

This statement is usually used when a store or commit fails. 

To avoid currency problems, use rollback (or commit) at the highest level of the component tree for the current transaction, unless the component has the property Keep Data in Memory selected. In this case, you should use rollback at that level. The following illustration shows how to do this: 

Figure 1. Transaction Control at the Highest Level of the Component Tree  
![Graphical content.](../images/fig13_9.jpg)

The following example uses rollback when a store statement fails: 

     ; trigger Store
    store
    if ($status < 0)
       message "Store error number %%$status."
       rollback
    else
       message "Store done."
       commit
    endif

**Related Information**  

Transaction Control

[commit](commit.md "Commit a transaction to a DBMS or path.")

store