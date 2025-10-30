[📋 Table of Contents](../toc.md)

---

# DBMS and Uniface Characteristics

Before developing database connectors for Uniface, you need to be familiar with the DBMS and Uniface characteristics that are relevant for the developer of a DBMS connector.

**Subtopics**

  * Types of DBMS  
Uniface recognizes two kinds of DBMSsthose that manage records or files (_record-level_ DBMS) and those that are able to manage individual fields within records (_field-level_ DBMS). 
  * [Database Cursors](Cursors.md)  
Some DBMSs support a feature called _cursors_. A database cursor identifies the internal state of execution of a DML statement in the DBMS itself. 
  * Transactions  
Most DBMSs support the concept of transactions. A transaction is a sequence of DML statements which constitute a logical unit of work.
  * Global Transactions and TM-Controlled Database Connectors  
Transactions can be controlled by Uniface via a DBMS connector, in which case they are local transactions, or by a 3rd party transaction manager , in which case they are global transactions. When a transaction manager is used, the Uniface database connector is referred to as being TM-controlled. 
  * Logon Paths and Locking  
Some DBMSs allow an application to open multiple logon paths. The DBMS maintains a state with each logon path as if every path were connected to a different application. To manage concurrent access, Uniface supports several different locking strategies and a version mechanism to improve locking performance.
  * Primary Key and Physical Row Addresses  
A DBMS connector needs to uniquely identify each record, either by means of a primary key or a unique identification based on a physical access technique.
  * Views  
Some DBMSs support views, which are named tables that are derived from one or more underlying base tables by a query. They do not exist as a normal base table.
  * Uniface Packing Codes  
Packing codes are mappings between Uniface data types and DBMS storage formats. When writing a field, Uniface passes the data and a valid packing code to the DBMS connector, which uses the packing code to determine the appropriate storage format for storing the data in the target DBMS. Packing codes also determine how data is interfaced with 3GL routines. 
  * Structure of the Uniface Record  
Uniface distinguishes between the fixed part and the variable part of the record.
  * Stored Procedures  
Some DBMSs support a feature called a stored procedure. A stored procedure is a program written in the native query language which is compiled by the DBMS and stored in the database. 
  * [Buffer Areas Available to the Connector](Buffer_areas_available_to_the_connector.md)  

  * Stepped Hitlist and Select Cache  
When retrieving data from a database, Uniface stores the retrieved records into an internal Uniface data structure called the _stepped hitlist_. This mechanism retrieves groups of records into the component, instead retrieving the complete table, which can cause the user to experience considerable delays.
  * Error Handling  
Uniface provides an error handling mechanism that allows you to trap errors defined by Uniface, the connector, and the DBMS.
  * Referential Integrity  
By default, Uniface handles referential integrity checking. For some databases, it is possible for the database itself to handle referential integrity checking. 
  * Double-Byte Character Strings  
Multibyte character sets are available for use with Uniface. Only connectors for databases that support double-byte data need to be changed.