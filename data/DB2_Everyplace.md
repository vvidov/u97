[📋 Table of Contents](../toc.md)

---

# DB2 Everyplace

The DBE connector enables you to integrate DB2 Everyplace databases with Uniface.

The DB2 Everyplace database is intended for use on mobile devices. The server side of DB2 Everyplace can be either a regular UDB DB2 database, or a DB2 Everyplace database, with the same limited functionality as on the mobile device. 

Connector Attribute/Feature  |  Description  
---|---  
Mnemonic: |  DBE  
Supported Version: |  Windows Mobile and normal Windows platforms.  For the supported platforms and product versions, see the Platform Availability Matrix.  
SQL scripts: |  Not supported.  DBE databases should not be used as a repository, so no SQL scripts are provided. User data tables are created on the fly.  
Supported Utilities: |  None.   
Environment Considerations |  Both the Uniface Server and DBE network capabilities can be used. Uniface is used to connect Uniface to the connector, and the DBE network capabilities are used to communicate between the connector and the DB2 database.   
  
**Subtopics**

  * Database Access on DBE  
A DB2 Everyplace database is actually a directory in which files reside which represent database objects such as tables.
  * Support for Unicode in DBE Connector  
DB2 Everyplace is Unicode enabled, but to use Unicode on mobile devices you usually need to install additional Unicode fonts and configure Uniface to use them.
  * DBE Data Packing  
DB2 Everyplace does not support all the data types (storage formats) that UDB DB2 supports, so data types must be carefully chosen when UDB DB2 is used as the server database. Otherwise, it may not be possible to use some tables on the mobile device. 
  * DBE Connector Options  
You can assign connector options by setting USYS$DBE_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

**Related Information**  

DBMS Connector Overview