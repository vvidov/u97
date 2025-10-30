[📋 Table of Contents](../toc.md)

---

# Database Access on Microsoft SQL Server

## Logon Information

In the assignment file under the [PATHS] section, enter a path in the following format: 

     $MSS MSS:DataSourceName:{Database}|{User}|{Password}

  * DataSourceNameconfigured ODBC data source name

  * Databasedatabase name; optional if a default database is specified in the ODBC DSN (Data Source Name) 

  * User and Passworduser and password as configured in the ODBC data source; optionalcan be left empty if integrated security is used.

From Proc, the following format is used: 

     open "DataSourceName:Database|User|Password","MSS"

## Using MS-SQL as the Repository

Microsoft SQL Server can be used for the Uniface Repository. To do so:

  1. Use the SQL scripts provided with the installation kit to create the Repository. Edit the scripts before running them to add a suitable use database statement. These scripts create the necessary tables, indexes, triggers, and stored procedures. 

  2. In the dbms.asn file located in the \common\adm directory, modify the $DBMS path to point to the MSS logon path. For example:
         
         [PATHS]
         $DBMS MSS:

## Open/Close Support

Both the open and close Proc instructions are fully supported. 

For example, if a default database has been defined for data source ROSE, you can specify the Proc statement open as follows, where as is the user name and db the password: 

     open "ROSE:|sa|dba","mss"

Integrated security is assumed if you do not supply a user and password in the assignment file or the open Proc statement. For example, to log onto data source ROSE, database test with integrated security, you must specify the Proc statement open as follows: 

     open "ROSE:test||","mss"

## Loss of Connection

If the SQLState is 08S01 (Communication link failure), indicating that the connection with the database has been lost, the MSS connector returns -9 in $procerror or $status.

**Subtopics**

  * Using Microsoft SQL Server for the Repository