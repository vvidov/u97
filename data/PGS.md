[📋 Table of Contents](../toc.md)

---

#  PostgreSQL

Connector Feature |  Description  
---|---  
Mnemonic |  PGS  
Supported DBMS version |  For the supported platforms and product versions, see Platform Availability Matrix.  
SQL support |  Communication with database in SQL |  Yes  
SQL Workbench |  Yes  
sql Proc statement  |  Yes  
read Proc statement where clause |  Yes  
Stored procedures |  Uniface-generated procedures |  Yes  
Service stored procedures |  Yes  
Unicode support |  |  Yes  
Pagination support |  |  Yes  
Uniface Repository scripts |  |  Yes  
Supported utilities |  Generate Create Table Scripts |  Yes  
Generate Referential Integrity Scripts |  Yes  
Load Definitions Utility. For more information, see [Load Definitions Utility for PostgreSQL](pgsLoadDefinitions.md "The Load Definitions utility is supported for PostgreSQL databases."). |  Yes  
  
**Subtopics**

  * [Installation and Configuration of PGS Connector](pgsInstallConfig.md)  
The PGS connector makes use of ODBC to connect to PostgreSQL database. You must therefore install the PostgreSQL ODBC driver before connecting Uniface to your PostgreSQL database.
  * [PGS Connector Options](pgsConnectorOptions.md)  
You can assign connector options by setting USYS$PGS_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.
  * [Data Packing for PostgreSQL](pgsDataPacking.md)  
Uniface packing codes are mapped to PostgreSQL storage formats (data types).
  * [Load Definitions Utility for PostgreSQL](pgsLoadDefinitions.md)  
The Load Definitions utility is supported for PostgreSQL databases.
  * [Table and Field Management on PostgreSQL](pgsTableMgmt.md)  

  * [SQL Support for PostgreSQL](pgsSqlSupport.md)  
The PGS connector supports the sql Proc instruction. Some restrictions apply. 
  * [Stored Procedures on PostgreSQL](pgsStoredProcedures.md)  
Whenever possible or desirable, the connector generates stored procedures for most basic I/O operations. A stored procedure encapsulates one or more SQL statements and is stored in compiled format. During execution, the parsing phase can be skipped. 
  * [Service Stored Procedures on PostgreSQL](pgsServiceStoredProcedures.md)  
Service stored procedures are supported for the PGS connector.
  * [Support for Unicode in PGS Connector](pgsUnicodeSupport.md)  
The Uniface PGS connector for PostgreSQL supports the full Unicode range.

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")