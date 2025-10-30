[📋 Table of Contents](../toc.md)

---

# EDB

EDB (Embedded Database) databases are native to Windows Mobile 5.0 and higher. Most Windows Mobile applications such as Contacts and Calendar store their data in EDB databases.

Connector Attribute/Feature  |  Description |  Details  
---|---|---  
Mnemonic: |  EDB |    
Supported Version: |  Windows CE |  For the supported platforms and product versions, see the Platform Availability Matrix.  
SQL scripts: |  Not supported. |  EDB databases should not be used as a repository, so no SQL scripts are provided. User data tables are created on the fly.  
Supported Utilities: |  None.  |  Create Table, Create Script and Load Definitions are not supported on EDB  
Database Access |  $EDB {=} EDB:\Volume\EDBUserName|EDBPassword |  [Database Access on EDB](EDB_DatabaseAccess.md)  
Data Types and Packing |  |  [EDB Data Packing](EDB_DataPacking.md)  
SQL Support |  EDB does not support SQL as such, but the EDB connector provides some statements that can be used to get information about the database. |  EDB SQL Support  
  
## Terminology

EDB uses different terminology than other databases. 

Normal DBMS Term |  EDB Term  
---|---  
Database or schema |  Volume   
Table |  Database   
Field |  Property   
  
**Subtopics**

  * [Database Access on EDB](EDB_DatabaseAccess.md)  

  * [EDB Connector Options](EDB_ConnectorOptions.md)  
You can assign connector options by setting USYS$EDB_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 
  * [EDB Data Packing](EDB_DataPacking.md)  

  * EDB SQL Support  
EDB does not have a DDL (Data Definition Language) or a DML (Data Manipulation Language) so the sql Proc statement cannot be used to have EDB execute queries or create tables. However, the EDB connector provides some statements for use with the sql statement which can be used to retrieve information from a volume or a database.