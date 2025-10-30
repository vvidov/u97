[📋 Table of Contents](../toc.md)

---

# Oracle

The Oracle DBMS connector enables you to integrate Oracle databases with Uniface. 

Connector Feature |  Description  
---|---  
Mnemonic: |  ORA  
Supported Version: |  For the supported platforms and product versions, see Platform Availability Matrixand Supported Oracle Products.  
Supported utilities |  Create Table, Create Scripts, and Load Definitions are all supported.  
SQL support |  Supported.   
Stored procedures support |  Supported.   
  
**Subtopics**

  * Environment Considerations for Oracle  

  * SQL Scripts for Oracle  
To use the Create Table script (oraVrdt.sql) with some connector options set, you must first edit the script.
  * [Oracle Connector Options](ORACLE_DRIVER_OPTS.md)  
To set connector options, use the USYS$ORA_PARAMS assignment setting in the [DRIVER_SETTINGS] section of the assignment file. 
  * Database Access on Oracle  

  * Record Management on Oracle  
Uniface can access and create tables with columns and constraints, indexes, and stored package specifications and stored package bodies. Uniface can also access views which have been defined in the application model. 
  * [Data Retrieval on Oracle](ORACLE_DATA_RET_CONSID.md)  
The read and selectdb Proc statements are supported, with some restrictions.
  * [Oracle Data Packing](ORACLE_DATA_TYPES.md)  

  * 3GL Support on Oracle  

  * Oracle Performance Issues  

  * [Oracle Error Messages](ORACLE_ERROR_MESSAGES.md)  
Oracle error numbers and connector error numbers are returned in $dberror. 

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")