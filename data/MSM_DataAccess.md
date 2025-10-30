[📋 Table of Contents](../toc.md)

---

# Database Access on MSM

A Microsoft SQL Server Mobile/Compact database is a file with extension .sdf that resides on your Windows Mobile device in its file system. In the connect string in the assignment file, you specify this file name.

It does not support the concept of a user, but the file may be password-protected. Therefore, the username part of the logon path must be empty, and the password part must contain the password with which the database is protected, or empty, if it is not password protected. 

Specify the logon path for the MSM connector with the following assignment: 

$MSM MSM:Directory\DatabaseFileName:||MSMPassword 

For example: 

     $MSM = MSM:\Temp\mydb.sdf:||Password

In this example, the file that Microsoft SQL Server Mobile/Compact will create or expect to find is \Temp\mydb.sdf, and it is password protected. A database .sdf file with default attributes will be created on the fly by Uniface if the create db=on option is used. 

## Setting Database Attributes

If you need different attributes, such as a different sort order or case-sensitive ordering (possible with version 3.5 service pack 1), you can create one using MS SQL Server Management Studio (File ► Connect Object Explorer) or Visual Studio (Tools ► Connect To Database). If you specify a password for the new database file, make sure to specify the same password in the $MSM path definition in the assignment file. 

**Related Information**  

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

[create db](create_db.md "If the database file does not yet exist, creates a database file in the path specified by the connector setting.")