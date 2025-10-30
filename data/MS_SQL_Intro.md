[📋 Table of Contents](../toc.md)

---

# Microsoft SQL Server

The Microsoft SQL Server DBMS connector (MSS) enables you to integrate MS SQL databases with Uniface.

Connector Feature |  Description  
---|---  
Mnemonic: |  MSS  
Supported Version: |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  Load Definitions, Create Table and Create Scripts are all supported.  
SQL support |  Supported.   
Stored procedures support |  Supported.   
  
**Subtopics**

  * [Environment Considerations for Microsoft SQL Server](MSS_NETWORK_CONSID.md)  
The MSS connector makes use of ODBC to connect to Microsoft SQL Server, and requires the correct the ODBC Driver for SQL Server or the SQL Server Native Client version to be installed on the client machine. 
  * [Supported Utilities on Microsoft SQL Server](MSS_CREATE_TBL.md)  
The Create Table, Create Script, and Load Definitions utilities are all supported. 
  * [MSS Connector Options](MSS_ConnectorOptions.md)  
You can assign connector options by setting USYS$MSS_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.
  * [Database Access on Microsoft SQL Server](MSS_LOGON_PATH.md)  

  * [Referential Integrity Management on Microsoft SQL Server](MSS_REF_INTEGRITY_MGT.md)  
The MSS connector for Microsoft SQL Server (MS SQL) provides complete DBMS support for referential integrity. Relationships between foreign keys and primary keys or candidate keys are supported. 
  * [Data Retrieval on Microsoft SQL Server](MSS_DATA_RET_CONSID.md)  
The MSS connector fully supports the read and selectdb Proc statements, with some restrictions. 
  * [SQL Support for Microsoft SQL Server](MSS_SQL_SUPPORT.md)  
The MSS connector supports the sql Proc instruction. Some restrictions apply. 
  * [Stored Procedures on Microsoft SQL Server](MSS_STORED_PROCEDURES_SUPPORT.md)  
Whenever possible or desirable, the connector generates stored procedures for most basic I/O operations. A stored procedure encapsulates one or more SQL statements and is stored in compiled format. During execution, the parsing phase can be skipped. 
  * [Data Packing for Microsoft SQL Server](MSS_DATA_TYPES.md)  
Uniface packing codes are mapped to MS SQL storage formats (data types).

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")