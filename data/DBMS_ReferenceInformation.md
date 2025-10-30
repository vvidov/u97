[📋 Table of Contents](../toc.md)

---

# DBMS Connector Overview

This section provides an overview of supported functionality and limitations for _all_ DBMS connectors.

Each Uniface database connector is identified in Uniface by a 3-character mnemonic, and each one has its own set of limits, SQL scripts and utilities, and properties that you can configure using the DBMS options provided.

For the supported platforms and product versions for your DBMS, refer to the Platform Availability Matrix.

The connector mnemonic is used in assignment files to designate the connector version, the path to the connector, and the options to be used. For more information, see [[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.") and Paths and Path Assignments.

Table 1. Connector Mnemonics Connector Mnemonic |  Database   
---|---  
DB2 |  DB2. For more information, see [DB2](DB2_Intro.md "The DB2 database connector enables you to integrate DB2 databases with Uniface.").  
DBE |  DB2 Everyplace. For more information, see [DB2 Everyplace](DB2_Everyplace.md "The DBE connector enables you to integrate DB2 Everyplace databases with Uniface.").  
EDB |  EDB. For more information, see EDB.  
INF |  Informix. For more information, see Informix.  
INS |  Ingres. For more information, see Ingres.  
LDP |  LDAP Connector. For more information, see LDAP Connector.  
MSS |  Microsoft SQL Server. For more information, see Microsoft SQL Server.  
MSM |  Microsoft SQL Server Mobile/Compact Edition. For more information, see Microsoft SQL Server Mobile/Compact Edition.  
MQL |  MySQL. For more information, see MySQL.  
OD0, OD1, OD2 |  ODBC. For more information, see ODBC.  
ORA |  Oracle. For more information, see Oracle.  
ORL |  Oracle Lite. For more information, see Oracle Lite.  
PGS |  PostgreSQL. For more information, see PostgreSQL.  
RDB |  Rdb. For more information, see Rdb.  
RMS |  RMS. For more information, see RMS.  
HAN |  SAP HANA. For more information, see SAP HANA.  
SEQ |  Sequential. For more information, see Sequential.  
SOL |  solidDB. For more information, see solidDB.  
SLE |  SQLite. For more information, see SQLite.  
SYB |  Sybase. For more information, see Sybase.  
TXT |  Text. For more information, see TXT.  
  
**Subtopics**

  * [Database Scripts](DatabaseScripts.md)  
For most supported databases, Uniface provides a set of SQL scripts to create the tables required for a Uniface Repository, and ensure their referential integrity. Depending on the database, other scripts may be provided. 
  * [Supported Uniface Database Utilities](DatabaseUtilities.md)  
Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity
  * Support for open and close Proc Statements  
DBMS connectors fully support the open and close Proc instructions. 
  * [DBMS Connector Limits](ConnectorLimits.md)  
Each database can impose restrictions on the size, number or length of tables, records, fields, keys, and indexes.
  * [Database Integrity Support](DatabaseIntegritySupport.md)  
Database integrity support includes referential integrity checking, locking, and transation control, including two-phase commit. The type and degree of support for these features varies with the database.
  * [Data Retrieval Support](DataRetrievalSupport.md)  
In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases. 
  * SQL and Stored Procedures Support  
For SQL-enabled databases, you can use the sql Proc instruction and SQL Editor to send SQL instructions to the database. Some databases also support stored procedures.