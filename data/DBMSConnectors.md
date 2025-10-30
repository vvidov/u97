[📋 Table of Contents](../toc.md)

---

# Database Connectors

To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages. 

Uniface provides connectors for most industry-recognized relational database systems, such as Oracle and Microsoft SQL Server, as well as for record-based systems such as RMS, and for LDAP directory servers. It also provides an API so that you can create your own connector.

A database connector is responsible for: 

  * Translating Uniface I/O requests into the data definition language (DDL) or data manipulation language (DML) that the database system uses. For relational database systems, the DML is usually SQL.

  * Mapping Uniface data types to the data types of its target database. In Uniface the database data types are known as storage formats, and the mapping from Uniface data type to storage format is called a packing code.

  * Generating stored procedures for databases that support them, and calling them where applicable. 

The use of connectors to support I/O interaction with DBMSs enables a Uniface application to be independent of the databases in use. Each Uniface database entity has a property that determines its path to a database connector. This can be the default database connector set during installation, or any other available connector. When deploying the application, you can use path assignments to choose a different database and connector for that entity. 

**Subtopics**

  * DBMS Connector Overview  
This section provides an overview of supported functionality and limitations for _all_ DBMS connectors.
  * Configuring the Database Connector  
When Uniface is installed, it is configured to use the default database for the platform. In most cases, you will need to configure Uniface to connect to a different database, or to several databases.
  * [Database Connector Options](DatabaseConnectorOptions.md)  
Most Uniface database connectors have optional parameters, known as connector options. Connector options usually set database-specific parameters; some connector options are available on many database connectors. 

**Uniface DBMS Connectors**  

[DB2](DB2_Intro.md "The DB2 database connector enables you to integrate DB2 databases with Uniface.")

[DB2 Everyplace](DB2_Everyplace.md "The DBE connector enables you to integrate DB2 Everyplace databases with Uniface.")

EDB

Informix

Ingres

LDAP Connector

Microsoft SQL Server

Microsoft SQL Server Mobile/Compact Edition

MySQL

ODBC

Oracle

Oracle Lite

PostgreSQL

Rdb

RMS

SAP HANA

Sequential

solidDB

SQLite

Sybase

TXT

**Uniface Network Connector**  

TCP/IP and IPv6 Connector

**Related Information**  

Database Connector Interface

Paths and Path Assignments

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")