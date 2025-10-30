[📋 Table of Contents](../toc.md)

---

# SQL and Stored Procedures Support

For SQL-enabled databases, you can use the sql Proc instruction and SQL Editor to send SQL instructions to the database. Some databases also support stored procedures.

The following table shows the functionality supported by the database connector

  * SQL Support?indicates whether you can use the sql Proc instruction and SQL Editor to send SQL instructions to the database. For more information, see sql and SQL Editor.

  * Stored Procedures?indicates whether the connector can generate stored procedures for the most basic I/O operations. 

  * Service Stored Procedures?indicates whether the connector supports service stored procedures, which enable stored procedures to be executed using the activate Proc statement. For more information, see [Service Stored Procedures (SSPs)](Service_stored_procedures.md "Uniface supports the execution of DBMS stored procedures by using the activate statement to address a Stored Procedure Component defined with the Signature Editor. This concept is referred to within Uniface as Service Stored Procedures.") and [Define Signatures for Service Stored Procedures](DefineSignatureForStoredProcedures.md "Create a signature for a service stored procedure, in which one or more stored procedures are represented to Uniface as operations.").

Table 1. SQL and Stored Procedures Support Connector |  SQL Support? |  Stored Procedures? |  Service Stored Procedures? |  Details  
---|---|---|---|---  
DB2 |  Yes |  Yes |  Yes |  For more information, see [SQL Support on DB2](DB2U_SQL_SUPPORT.md) and [DB2 Service Stored Procedures](DB2U_STORED_PROCEDURES_SUPPORT.md "DB2 service stored procedures can be invoked by creating a Uniface signature and using the activate Proc instruction.").  
DB Everyplace |  Yes |  No |  No |    
EDB |  No |  No |  No |  Non-SQL statements can be used to get some information from EDB. For more information, see [EDB SQL Support](EDB_SQLSupport.md "EDB does not have a DDL \(Data Definition Language\) or a DML \(Data Manipulation Language\) so the sql Proc statement cannot be used to have EDB execute queries or create tables. However, the EDB connector provides some statements for use with the sql statement which can be used to retrieve information from a volume or a database.").  
Informix |  Yes |  Yes |  Yes |  For more information, see [SQL Support on Informix](INF_SQL_SUPPORT.md), [Informix Stored Procedures](INF_STORED_PROCEDURES_SUPPORT.md), and [Informix Service Stored Procedures](INF_SERVICE_STORED_PROCS.md "Uniface can execute Informix stored procedures by activating a stored procedure service, define in the Signature Editor.").  
Open Ingres |  Yes |  Yes |  No |  For more information, see [SQL Support on Ingres](INS_SQL_SUPPORT.md) and [Ingres Stored Procedures](INS_STORED_PROCEDURES_SUPPORT.md).  
LDAP |  No |  No |  No |    
MS SQL Server |  Yes |  Yes |  Yes |  For more information, see [SQL Support for Microsoft SQL Server](MSS_SQL_SUPPORT.md "The MSS connector supports the sql Proc instruction. Some restrictions apply."), [Stored Procedures on Microsoft SQL Server](MSS_STORED_PROCEDURES_SUPPORT.md "Whenever possible or desirable, the connector generates stored procedures for most basic I/O operations. A stored procedure encapsulates one or more SQL statements and is stored in compiled format. During execution, the parsing phase can be skipped."), and [Service Stored Procedures on Microsoft SQL Server](MSS_ServiceStoredProcedures.md "Service stored procedures are supported for the Microsoft SQL Server connector.").  
MS SQL Server Mobile/Compact |  Yes |  No |  No |    
MySQL |  Yes |  No |  Yes |  For more information, see [SQL Support on MySQL](MySQL_SQL_SUPPORT.md "Both the sql Proc instruction and SQL Editor are supported.") and [MySQL Service Stored Procedures](MySQL_SERVICE_STORED_PROCS.md).  
ODBC |  Yes |  No |  No |  For more information, see [SQL Support on ODBC](ODBC_SQL_SUPPORT.md).  
Oracle |  Yes |  Yes |  Yes |  For more information, see [SQL Support on Oracle](ORACLE_SQL_SUPPORT.md "Both the sql Proc statement and the SQL Editor are supported.") and [Oracle Stored Packages](ORACLE_STORED_PACKAGES.md "Uniface generates stored packages containing procedures for most basic I/O operations.").  
Oracle Lite |  Limited |  No |  No |  For more information, see [Oracle Lite Limitations](ORL_Limitations.md).  
PostgreSQL |  Yes |  Yes |  Yes |  For more information, see [SQL Support for PostgreSQL](pgsSqlSupport.md "The PGS connector supports the sql Proc instruction. Some restrictions apply."), [Stored Procedures on PostgreSQL](pgsStoredProcedures.md "Whenever possible or desirable, the connector generates stored procedures for most basic I/O operations. A stored procedure encapsulates one or more SQL statements and is stored in compiled format. During execution, the parsing phase can be skipped."), and [Service Stored Procedures on PostgreSQL](pgsServiceStoredProcedures.md "Service stored procedures are supported for the PGS connector.").  
Rdb |  Yes |  Yes |  No |  For more information, see [SQL Support on Rdb](RdB_SQL_SUPPORT.md).  
RMS |  No |  No |  No |    
SAP HANA |  Yes |  No |  No |  For more information, see [SQL Support for SAP HANA](HAN_SqlSupport.md "The HAN connector supports the sql Proc instruction and the SQL Workbench. SQL can also be used in the where clause of the read statement.").  
Sequential |  No |  No |  No |    
solidDB |  Yes |  No |  No |  For more information, see [SQL Support on solidDB](SOLID_SQL_SUPPORT.md "Both the sql Proc instruction and SQL Editor are supported.").  
SQLite |  Yes |  No |  No |  For more information, see [SQL Support on SQLite](SLE_SQLSupport.md "Both the sql Proc instruction and SQL Editor are supported.").  
Sybase |  Yes |  Yes |  Yes |  For more information, see SQL Support on Sybase. For more information, see Sybase Stored Procedures.  
TXT |  No |  No |  No |    

**Related Information**  

sql

[Service Stored Procedures (SSPs)](Service_stored_procedures.md "Uniface supports the execution of DBMS stored procedures by using the activate statement to address a Stored Procedure Component defined with the Signature Editor. This concept is referred to within Uniface as Service Stored Procedures.")

[Define Signatures for Service Stored Procedures](DefineSignatureForStoredProcedures.md "Create a signature for a service stored procedure, in which one or more stored procedures are represented to Uniface as operations.")