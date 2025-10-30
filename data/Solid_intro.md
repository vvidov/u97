[📋 Table of Contents](../toc.md)

---

# solidDB

The solidDB (SOL) DBMS connector enables you to integrate solidDB databases with Uniface. 

Connector Feature |  Description  
---|---  
Mnemonic |  SOL  
Supported DBMS version |  For the supported platforms and product versions, see Platform Availability Matrix.  
SQL support |  Communication with database in SQL |  Yes  
SQL Workbench |  Yes  
sql Proc statement  |  Yes  
read Proc statement where clause |  Yes  
Stored procedures |  Uniface-generated procedures |  No  
Service stored procedures |  No  
Unicode support |  |  Yes  
Pagination support |  Use the offset option of the read statement to use database-based pagination instead of the Uniface hitlist. For more information, see [offset](read_75F5E75D570358DD24E1CA8FDD5CCEC3.html#reference_75F5E75D570358DD24E1CA8FDD5CCEC3__section_1B55261E4FA84A24B5A715C8B2F6EE8F). |  Yes  
Uniface Repository scripts |  solidDB can be used for the Uniface Repository. |  Yes  
Supported utilities |  Generate Create Table Scripts |  Yes  
Generate Referential Integrity Scripts |  No  
Load Definitions Utility |  No  
  
**Subtopics**

  * Installation and Configuration Considerations for solidDB  

  * [solidDB Data Packing](SOLID_DATA_TYPES.md)  

  * Database Access on solidDB  

  * [Data Retrieval on solidDB](SOLID_DATA_RET_CONSID.md)  
The SOL connector fully supports the read and selectdb Proc statements, with some restrictions. 
  * [Database Integrity on solidDB](Solid_databaseIntegrity.md)  
Referential integrity is handled by Uniface. 
  * SQL Support on solidDB  
Both the sql Proc instruction and SQL Editor are supported. 

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")