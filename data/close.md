[📋 Table of Contents](../toc.md)

---

# close

Log off from the specified path or from all paths. 

close {"PathString"} 

## Parameters

PathStringa string constant that contains the name of a DBMS or network path; for example, "$ORA". (Although the leading dollar sign ($) is not required, it is recommended that you include it as part of the path named in PathString.)

  * If PathString is omitted, close closes all DBMS paths and all network paths, including paths to remote components. 

  * If PathString is a DBMS path, close closes all open tables and files for all the entities on PathString, and logs off from the database. 

  * If PathString is a network path to a Uniface File Server, close closes all the entities on PathString, logs off from the databases accessed using PathString, and closes the network connection. 

  * If PathString is a network path to a Uniface Application Server, close closes all remote component instances on the path; stops the synchronous Application Server, if applicable; and closes the network connection. 

## Return Values

Table 1. Values returned by close in $status Value  |  Meaning   
---|---  
0  |  The path was successfully closed.   
-3  |  Exceptional I/O error (hardware or software).   
-16  |  Network error: unknown.   
  
Table 2. Values commonly returned by $procerror following close Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
-1107  |  <UPROCERR_PATH> |  The path name is not correct or the path does not exist, for example, no assignment is found for the path.   
  
## Use

Allowed in all Uniface component types.

## Description

When you close a path that leads to DBMS tables or files, it is recommended that a commit or rollback be performed before the close. In this way, the application does not rely on the behavior of the DBMS and behaves consistently. 

The following example shows the use of the close statement to log off from all DBMSs: 

    ; trigger: Detail
    
    if ($status = 1)
        rollback
        close
        apexit
    endif

The following statement closes the database identified by path $RMS: 

    close "$RMS"

The following statement closes the user-defined path $MY_PATH: 

    close "$MY_PATH"

**Related Information**  

[askmess](askmess.md "Display a message and wait for the user's response.")

message

[putmess](putmess.md "Append text to the message frame.")

[$putmess](putmess.md "Return or set the contents of the message frame.")

commit

rollback