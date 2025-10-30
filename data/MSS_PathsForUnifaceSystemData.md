[📋 Table of Contents](../toc.md)

---

# Using Microsoft SQL Server for the Repository

Microsoft SQL Server (MS SQL) is a good database management system to use for Uniface system information. In other words, $IDF, $UUU, $SYS, and $DEF can all be assigned to MSS. You can set these assignments set as follows: 

  * $MSS= ROSE:repository||

  * $IDF= $MSS

  * $SYS= $MSS

  * $UUU= $MSS

  * $DEF= $MSS

## $IDF

$IDF is the assignment for the Application Objects Repository (Repository). If held in MS SQL, it is advisable to create at least a 4 MB application database to hold the application definition and the data. 

## $UUU (UOBJ)

$UUU is the assignment for the UOBJ file. This file holds system information used by the Uniface run-time system, including all the compiled messages and Proc code. 

Uniface must have access to this file before any application can start. Therefore, if MS SQL manages UOBJ, you must provide logon information either in the command line or in an assignment table. 

You can create a simple shell script or DCL procedure to ask for the user name and password information before invoking Uniface. If you do not specify a user name, the operating system name is used. If you do not specify a database, the default database for that user is used. This is specified inside the Microsoft SQL server. If you do not specify a password, a default of NULL is used. 

## Accessing Multiple Databases

Uniface allows an application to access multiple databases by using the entity-to-entity settings in assignment files. The quoted identifier flag cannot be enabled when using multiple databases.