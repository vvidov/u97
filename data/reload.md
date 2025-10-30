[📋 Table of Contents](../toc.md)

---

# reload

Reread and lock the current occurrence from the database. 

reload{/nolock} 

## Switches

/nolockreread the current occurrence without locking them in the database.

## Return Values

If the occurrence exists, the usual values returned in $status during database interaction apply. 

Table 1. Values returned by reload in $status  Value  |  Meaning   
---|---  
0  |  Data successfully reloaded.   
-1  |  Record not found: end of file encountered.   
-2  |  Occurrence not found: table is empty.   
-3  |  Exceptional I/O error (hardware or software).   
-11  |  Occurrence already locked.   
-16  |  Network error: unknown.   
  
Table 2. Values commonly returned by $procerror following reload Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
  
## Use

Allowed in all Uniface component types except static and dynamic server pages.

## Description

The reload statement reads the updated version of the current occurrence into the component and locks it in the database. This statement is used in combination with the lock statement to reload an occurrence from the database which has been modified by another user. It should only appear in the Lock trigger. 

![Note icon](../images/note_icon.gif)Note:  Neither reload nor reload/nolock is supported by the TXT driver. 

The following example locks the record (with the lock statement) and if the record has been modified ($status is -10), performs a reload : 

    ; trigger <Lock>
    lock
    if ($status = -10)
      reload
    endif

**Related Information**  

[lock](lock.md "Lock the current occurrence in the database.")

[read](read_1.md "Fetch an occurrence of the hitlist.")