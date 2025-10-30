[📋 Table of Contents](../toc.md)

---

# lock

Lock the current occurrence in the database. 

lock

## Return Values

Table 1. Values Returned by lock in $status Value  |  Meaning   
---|---  
0  |  Occurrence is locked and can only be modified by the current process.  
-1  |  There is no active occurrence, or no entities are painted on the component.   
-2  |  Occurrence not found: table is empty. Occurrence removed since last retrieve.   
-3  |  The hit for the occurrence does not exist.   
-5  |  There is no hit for the occurrence or the occurrence is read-only (cannot be locked).   
-10  |  Occurrence has been modified or removed since it was retrieved; the occurrence should be reloaded.   
-11  |  Occurrence already locked.   
  
Table 2. Values Commonly Returned by $procerror Following lock Value  |  Error constant  |  Meaning   
---|---|---  
-1  |  <UGENERR_ERROR> |  An error occurred. For example, there is no active occurrence, or no entities are painted on the component.   
-2  |  <UIOSERR_OCC_NOT_FOUND> |  Occurrence or record not found; the table is empty or end of file was encountered. Occurrence removed since last retrieve.   
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
  
Other DBMS driver error codes can be returned in certain circumstances; refer to the appropriate connector documentation for information about your DBMS. 

## Use

Allowed in all Uniface component types.

## Description

The lock statement locks the database occurrence of the current occurrence. If the DBMS does not support database locking or if it uses optimistic locking, the statement is ignored. 

## Example: Using lock

The following example uses lock to lock a record, then uses the reload statement if the record has been modified: 

     ;trigger: Lock
    
    lock
    if ($status = -10)
       reload
    endif

**Proc**  

[$dberror](dberror.md "Return the error code reported by the DBMS.")

[commit](commit.md "Commit a transaction to a DBMS or path.")

read

reload

rollback

**Triggers**  

[Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.")

Read

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")