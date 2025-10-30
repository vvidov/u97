[📋 Table of Contents](../toc.md)

---

# Database Access on DBE 

A DB2 Everyplace database is actually a directory in which files reside which represent database objects such as tables.

In the connect string in the assignment file, you specify this directory followed by a backslash and a name of your choosing; this name is currently ignored by DB2 Everyplace, but future versions may need it.

Specify the logon path for the DBE connector with the following assignment: 

    $DBE DBE:Directory\DatabaseName:|DBEUserName|DBEPassword 

For example:

    $DBE = DBE:\Temp\mydb:|UserName|Password

In this example, the directory where DB2 Everyplace will create or expect to find its database objects is \Temp, and mydb is the name of the database, which is ignored.