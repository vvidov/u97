[📋 Table of Contents](../toc.md)

---

# Database Access on solidDB 

## Open/Close Support

The open and close Proc instructions are fully supported. 

## Logon Path

The solidDB connector uses CLI 2.0 to connect to the server and manipulate the DBMS. 

Specify the logon path for the connector as follows: 

     $SOL SOL:DataSourceName:{Database}|{UserName}|{Password}

Due to the design of the solidDB server, it is not possible to have multiple databases on one single server. Therefore, the database name can be omitted in the logon path. However, the separator (|) between the server name and the user name is still required when omitting the database name. For example: 

     $SOL SOL:nmpipe SOLID:|JACK|PAPERPLANE

If you want to connect to a remote database, use the tcpip keyword instead nmpipe, and specify a port number:

     $SOL SOL:tcpip IPAddress PortNumber:|{UserName}|{Password}

## Using Solid for the Repository 

The Uniface system information assignments $IDF, $UUU, $SYS and $DEF can all be assigned to solidDB. 

     $SOL= SOL:nmpipe SOLID:|username|password
    $IDF= $SOL
    $SYS= $SOL
    $UUU= $SOL
    $DEF= $SOL

$IDF is the assignment for the Repository. If held in solidDB, it is advisable to create at least a four MB application database to hold the application definition and the data. 

$UUU is the assignment for the UOBJ file. This file holds system information used by the Uniface run-time system, including all the compiled messages and Proc code. 

Uniface must have access to this file before any application can start. Therefore, if solidDB manages UOBJ, logon information must be provided either in the command line or in an assignment table. 

## Using Solid for the First Time

If you plan to use solidDB for the first time for the $IDF, $UUU or $SYS path, run the relevant .sql scripts delivered with the Uniface installation kit. These scripts create the necessary tables and indexes. 

## Loss of Connection

If the SQLState is 08S01 (Communication link failure), indicating that the connection with the database has been lost, the SOL connector returns -9 in $procerror or $status.

**Related Information**  

[Database Access](dbmsAccess.md "Uniface automatically opens the DBMS when a read or write Proc statement is issued. The path and logon details for the specific database \(or databases\) can be provided in an assignment file, a command line instruction, or in open Proc instruction.")

[Paths and Path Assignments](pathsAndAssignments.md "A path is a named route to a resource required by the application. A path can be to a DBMS connector, a network connector, a remote server, a GUI connector, or to another path. A path assignment is a setting that maps a path to the resource. Paths can be redirected to other paths, providing flexibility in configuration.")

[close](close.md "Log off from the specified path or from all paths.")

[open](open.md "Open the specified DBMS or path, or connect to the Uniface Router.")