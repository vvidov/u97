[📋 Table of Contents](../toc.md)

---

# DBMS Support

Uniface applications are typically enterprise applications that need to access data on one or more databases or database systems. Uniface enables applications to connect to a wide variety of data sources, including relational databases, files, or directory servers.

For example, an application could connect to an Oracle database, files on a server, and an LDAP server. Database connectors provide the interface between Uniface and specific databases. When developing Uniface applications, a database is also required as a Repository for Uniface application definitions.

Uniface supports most industry-recognized relational database systems, such as Oracle and Microsoft SQL Server, as well as file-based systems such as RMS, and LDAP directory servers.

The documentation in this collection describes how Uniface handles database I/O and includes the documentation for all the DBMS connectors Uniface provides.

**Subtopics**

  * [Types of Database](Databases.md)  
Uniface recognizes two kinds of database systemthose that manage individual fields within records (field-level DBMS) and those that manage records or files (record-level DBMS). 
  * Uniface I/O Behavior  
Uniface allows you to access data in multiple DBMSs in a uniform way, simultaneously. The term DBMS is used generically here to describe any structured form of data storage that Uniface understands. According to this definition, a record management system such as RMS is also a DBMS. All the actions carried out on database tables or files occur via the DBMS interface. 
  * Data Storage  
Field interface definitions determine how data is stored in a specific DBMS storage format, and how Uniface deals with the data when it is retrieved. The definitions specify the _Uniface data type_ and _packing codes_ , which are mapped by the DBMS connector to the DBMS data type, known as a _storage format_. 
  * Uniface Database Utilities  
Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity. For some databases, it is also possible to load database definitions into a Uniface application model, facilitating application development for existing databases. 
  * [Database Connectors](DBMSConnectors.md)  
To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages. 
  * Database Connector Interface  
Uniface provides an API for building your own database connectors. 

**Related Information**  

[Data Conversion](ABOUT_UNIFACE_DATA_CONVERSION.md "Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files.")