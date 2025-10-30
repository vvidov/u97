[📋 Table of Contents](../toc.md)

---

# Database Access on MySQL 

The MQL connector uses the MySQL client library to connect to the server and manipulate the DBMS. 

## Logon Path

Specify the logon path for the MQL connector with the following assignment: 

    $MQL MQL:HostId{+Port}:{Database}|{UserName}|{Password}

The default port is 3306. If you want to use a different port, explitly specify Port.

## Close and Open Support

The open and close instructions are fully supported. The open instruction opens the relevant path and attempts to log on to the database. The close instruction closes all tables and logs off from MySQL, shutting down that path. 

## Using MySQL for the Repository

MySQL is a good database management system to use for Uniface system information. In other words, $IDF, $UUU, $SYS and $DEF can all be assigned to MySQL. These assignments can be set as follows: 

    $MQL= MQL:host:database|username|password
    $IDF= $MQL
    $SYS= $MQL
    $UUU= $MQL
    $DEF= $MQL

$IDF is the assignment for the Application Objects Repository (Repository). If held in MySQL, it is advisable to create at least a four MB application database to hold the application definition and the data. 

$UUU is the assignment for the UOBJ file. This file holds system information used by the Uniface run-time system, including all the compiled messages and Proc code. 

Uniface must have access to this file before any application can start. Therefore, if MySQL manages UOBJ, logon information must be provided either in the command line or in an assignment table. 

**Related Information**  

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

Paths and Path Assignments