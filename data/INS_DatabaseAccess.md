[📋 Table of Contents](../toc.md)

---

# Database Access on Ingres 

## Open and Close

Both the open and close Proc instructions are fully supported.

## Logon Path

Logging on to Ingres occurs at operating system level, so users only need to provide the database name when logging on to a database. The DBMS Logon dialog appears if required. If you are an Ingres super user, you can specify a user name as well. 

**Related Information**  

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

Paths and Path Assignments