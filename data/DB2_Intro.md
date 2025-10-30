[📋 Table of Contents](../toc.md)

---

# DB2

The DB2 database connector enables you to integrate DB2 databases with Uniface. 

Connector Attribute/Feature |  Description  
---|---  
Mnemonic: |  DB2  
Supported Version: |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  Create Table and Load Definitions  
SQL support |  Yes  
Stored procedures support |  Yes  
  
**Subtopics**

  * [DB2 Limits](DB2U_LIMITS.md)  
DB2 has a large number of maximum values defined. Refer to your DB2 documentation for a complete list. 
  * [DB2 Connector Options](DB2U_ConnectorOptions.md)  
You can assign connector options by setting USYS$DB2_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector, unless specifically overridden. 
  * [DB2 Data Packing](DB2U_DATA_TYPES.md)  
Uniface data types and packing codes are mapped to DB2 storage formats.
  * [Database Access on DB2](DB2U_LOGON_PATH.md)  

  * [Data Retrieval on DB2](DB2U_DATA_RET_CONSID.md)  

  * [Table Management for DB2](DB2U_TABLE_MGT.md)  
Tables are created on the fly, or using the Create Table utility. 
  * [Referential Integrity Management for DB2](DB2U_REF_INTEGRITY_MGT.md)  
DB2 allows referential integrity constraints to be defined only on the primary key of a parent table (the one entity). Uniface allows relationships to be defined on both primary and candidate keys. DB2 does not support referential integrity on candidate keys, so Uniface must maintain the constraints if your application has any relationships defined on candidate keys.
  * [SQL Support on DB2](DB2U_SQL_SUPPORT.md)  

  * [DB2 Service Stored Procedures](DB2U_STORED_PROCEDURES_SUPPORT.md)  
DB2 service stored procedures can be invoked by creating a Uniface signature and using the activate Proc instruction.
  * Support for Unicode in DB2 Connector  
The Uniface DB2 connector enables Unicode support (with some limitations). By default, Unicode support is enabled. 
  * [DB2 Error Messages](DB2UErrorMessages.md)  
When an error has occurred, $dberror will be set to the error code DB2 has returned for that particular error. 

**Related Information**  

DBMS Connector Overview