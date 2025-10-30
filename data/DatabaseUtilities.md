[📋 Table of Contents](../toc.md)

---

# Supported Uniface Database Utilities

Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity

  * Load Definitions utility load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This enables you to create an application model based on an existing database. For more information, see Load Definitions Utility.

  * Create Table utilitygenerates SQL command scripts needed to build the database tables in supported DBMSs. The command file contains Data Definition Language (DDL) instructions for the chosen DBMS. These are based on definitions in the application model. For more information, see [Create Table Utility](Create_Table_utility.md "The Create Table utility generates SQL command scripts needed to build the database tables required for the application data.").

  * Create Script utilitygenerates DBMS-specific SQL scripts for maintaining referential integrity in the DBMS. The scripts map relationships defined in the application model to declarative constraints and database triggers in the database. For more information, see Create Script Utility.

Support for these utilities depends on the database connector.

Table 1. Supported Uniface Database Utilities Connector |  Load Definitions |  Create Table |  Create Script |  Details (where applicable)  
---|---|---|---|---  
DB2 |  Yes |  Yes |  No |  For more information, see Load Definitions Utility for DB2 and Create Table Utility for DB2.  
DBE |  No |  No |  No |    
EDB |  No |  No |  No |    
Informix |  Yes |  No |  No |  For more information, see Load Definitions Utility for Informix.  
Open Ingres |  Yes |  Yes |  Yes |  For more information, see Create Table Utility for Ingres. For more information, see Create Script Utility for Ingres.  
LDAP |  No |  No |  No |    
MS SQL Server |  Yes |  Yes |  Yes |    
MS SQL Server Mobile/Compact |  No |  No |  No |    
MySQL |  No |  Yes |  No |    
ODBC |  No |  Yes |  No |    
Oracle |  Yes |  Yes |  Yes |  For more information, see Load Definitions Utility for Oracle, Create Table Utility for Oracle, and Create Script Utility for Oracle.  
Oracle Lite |  No |  No |  No |    
PostgreSQL |  Yes |  Yes |  Yes |  For more information, see Load Definitions Utility for PostgreSQL.  
Rdb |  Yes |  Yes |  Yes |  For more information, see Load Definitions Utility for Rdb and Create Table Utility for Rdb.  
RMS |  No |  No |  No |    
SAP Hana |  No |  Yes |  No |    
Sequential |  No |  No |  No |    
solidDB |  No |  Yes |  No |    
SLE |  No |  Yes |  No |    
Sybase |  Yes |  Yes |  Yes |  For more information, see Create Table Utility for Sybase and Create Script Utility for Sybase.  
Text |  No |  No |  No |