[📋 Table of Contents](../toc.md)

---

# MySQL

The MySQL DBMS connector enables you to integrate MySQL databases with Uniface. 

Connector Feature |  Description  
---|---  
Mnemonic |  MQL  
Supported version |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  Create Table is supported. Load Definitions and Create Scripts are not supported.  
SQL support |  Supported.   
Stored procedures support |  Supported.   
  
**Subtopics**

  * Support for Unicode in the MQL Connector  
The Uniface MQL connector can support Unicode. By default, Unicode support is disabled. 
  * Environment Considerations for MySQL  

  * SQL Scripts for MySQL  
Uniface provides SQL scripts for creating Repository tables.
  * [MySQL Connector Options](MySQL_DRIVER_OPTS.md)  
You can assign connector options by setting USYS$MQL_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 
  * Database Access on MySQL  

  * Referential Integrity Management on MySQL  

  * [Data Retrieval on MySQL](MySQL_DATA_RET_CONSID.md)  
The offset option, order by, and where clauses of the read Proc statement are supported, with some restrictions. 
  * SQL Support on MySQL  
Both the sql Proc instruction and SQL Editor are supported. 
  * MySQL Service Stored Procedures  

  * [MySQL Data Packing](MySQL_DATA_TYPES.md)  

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")