[📋 Table of Contents](../toc.md)

---

# delete

Deletes the current occurrence from the database. 

delete

## Return Values

Table 1. Values returned by delete in $status  Value  |  Meaning   
---|---  
0  |  Data was successfully deleted.   
-1  |  No entities are painted on the component.   
-2  |  Occurrence not found.   
-3  |  Exceptional I/O error (hardware or software).   
-5  |  Update request for nonupdatable occurrence.   
-6  |  Exceptional I/O error on write request; for example, lack of disk space, no write permission, or violation of a database constraint. Check the message frame for details.   
-11  |  Occurrence already locked.   
-16  |  Network error: unknown.   
  
Table 2. Values commonly returned by $procerror following delete Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
-1  |  <UGENERR_ERROR> |  An error occurred. No entities are painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The delete statement deletes the current occurrence from the database. This statement should only be used in the Delete trigger and, with extreme caution, in the Delete Up trigger. If you do place it in another trigger, make sure that you lock the occurrence as soon as possible. 

The following example shows the use of the delete statement: 

    trigger _delete
    delete
    end ;end trigger

**Related Information**  

erase

remocc

store

[Delete](Delete.md "Location for handling the removal of occurrences marked for deletion when writing updates to the database.")

Delete Up

Store