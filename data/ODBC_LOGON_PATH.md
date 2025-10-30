[📋 Table of Contents](../toc.md)

---

# Database Access on ODBC

## Logon Path Specification

The logon path for the ODx Connector is specified with the following assignment: 

    $ODBC ODx:DataSourceName:|{UserName}|{Password}

The DBMS logon form appears when Uniface accesses the DBMS for the first time. 

The following information needs to be provided:

  * DatabaseDataSourceName

  * IdentifierUserName

  * PasswordPassword

![Note icon](../images/note_icon.gif)Note: An ODBC database cannot be used for the Uniface Repository.

## Open/Close Support

The open and close instructions are supported. The open instruction opens the relevant path and attempts to log on to the database. The close instruction closes all tables and logs off from the DBMS, shutting down that path. 

**Related Information**  

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

Paths and Path Assignments