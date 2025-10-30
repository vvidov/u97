[📋 Table of Contents](../toc.md)

---

# Windows CE Database Access

Uniface applications on Windows CE devices can access data on a local database located on the device itself, or on a remote database that is accessible via a wireless connection or a cradle. Typically, local databases can be synchronized with a remote database.

For local data storage, Uniface supports the following databases:

  * [DB2 Everyplace](DB2_Everyplace.md "The DBE connector enables you to integrate DB2 Everyplace databases with Uniface.")

  * [EDB](EDB_intro.md "EDB \(Embedded Database\) databases are native to Windows Mobile 5.0 and higher. Most Windows Mobile applications such as Contacts and Calendar store their data in EDB databases.")

  * Microsoft SQL Server Mobile/Compact Edition

  * Oracle Lite

  * Sequential

  * SQLite

DB2 Everyplace and Oracle Lite support a method of synchronizing data with a remote database server, with conflict resolution capabilities.

Access to remote databases is via TCP, which uses a wireless connection to access a remote Uniface Router. This router can provide access to all remote databases currently supported by Uniface on any OS capable of running the Uniface Router. Therefore, remote execution of services and reports and access to remote files and 3GL components is also supported implicitly. 

MS-SQL Server Mobile/Compact supports synchronization with an MS-SQL Server using Merge Replication.

**Subtopics**

  * Wireless Connectivity  
Uniface mobile applications use TCP to connect to a remote Uniface Router via a wireless network. The Uniface Router provides access to the Uniface Server for remote execution of services and reports and to remote databases. Loss of connection is handled gracefully to ensure easy reconnection, or disconnection without loss of data integrity.