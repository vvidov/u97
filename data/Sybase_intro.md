[📋 Table of Contents](../toc.md)

---

# Sybase

The Sybase DBMS connector enables you to integrate Sybase databases with Uniface. 

Connector  |  Description  
---|---  
Mnemonic: |  SYB  
Supported Version: |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  All. Create Table, Create Script, and Load Definitions are all supported.  
SQL support |  Supported.   
Stored procedures support |  Supported.   
  
**Subtopics**

  * Support for Unicode in the SYB Connector  
The Uniface SYB connector can support Unicode. By default, Unicode support is disabled. 
  * Environment Considerations for Sybase  

  * Sybase Performance Considerations  
You can use Sybase stored procedures and user options to improve the performance of your application. 
  * SQL Scripts for Sybase  
Uniface provides a complete set of SQL scripts for creating Repository tables and creating referential integrity constraints and rules. Additional scripts are provided for upgrading procedures.
  * SYB Connector Options  
You can assign connector options by setting USYS$SYB_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 
  * Database Access on Sybase  

  * Referential Integrity Management for Sybase  
The SYB connector provides referential integrity support by means of the Create Script utility. Relationships between foreign keys and primary keys or candidate keys are supported.
  * Data Retrieval on Sybase  
The SYB connector supports the read and selectdb Proc statements, with some restrictions.
  * Sybase Data Packing  

  * Sybase Views  

  * Sybase Error Messages  

  * Working with Sybase  

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")