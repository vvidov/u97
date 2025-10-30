[📋 Table of Contents](../toc.md)

---

# SQLite

The SLE database connector enables you to integrate SQLite databases with Uniface. 

![Note icon](../images/note_icon.gif)Note: SQLite is the default database provided for the Uniface Repository and is appropriate for single-user use. It is not recommended for a shared Uniface Repository. 

Connector Attribute/Feature |  Description  
---|---  
Mnemonic |  SLE  
Supported Version |  U1.0 For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  Create Table   
SQL support |  Yes  
Stored procedures support |  No  
Database encoding |  UTF-8  
  
**Subtopics**

  * Environment Considerations for SQLite  
It is strongly recommended that you have the SQLite database on a local drive. 
  * Support for Unicode in SLE Connector  
The Uniface SLE connector supports the full Unicode range.
  * Locking Support for SQLite  
The SQLite database has very limited support for concurrency. This has implications for the default locking strategy, hit list behavior, and transaction length. 
  * SLE Connector Options  
You can assign connector options by setting USYS$SLE_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 
  * Database Access on SQLite  
The SLE connector uses the embedded SQLite library to access and manipulate the DBMS file.
  * Database Integrity on SQLite  
Referential integrity is handled by Uniface.
  * Data Retrieval on SQLite  
The offset option, order by, and where clauses of the read Proc statement are supported.
  * SQL Support on SQLite  
Both the sql Proc instruction and SQL Editor are supported. 
  * SQLite Data Packing