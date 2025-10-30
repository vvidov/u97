[📋 Table of Contents](../toc.md)

---

# Database Integrity Support

Database integrity support includes referential integrity checking, locking, and transation control, including two-phase commit. The type and degree of support for these features varies with the database.

By default, Uniface handles referential integrity checking. For some databases, it is possible for the database itself to handle referential integrity, in which case a connector option disables or enables Uniface referential integrity. The name of this option is DBMS-specific and the default state depends on the DBMS connector used.

Uniface locking is supported for most databases, but some restrictions or special considerations may apply. DBMSs vary in their locking behavior (optimistic locking might be the DBMS default, or different locking strategies are applied in different circumstances). 

Uniface transactions can be explicitly defined with the commit and rollback Proc instructions, which are supported by most databases. Support for two-phase commit varies and other transaction control issues may apply.

For more information, see Referential Integrity, Locking Strategies, and Transaction Control..

Table 1. Database Integrity Support Connector |  DBMS Referential Integrity? |  Locking?  |  Commit/Rollback? |  Two-Phase Commit? |  Details  
---|---|---|---|---|---  
DB2 |  Yes |  Yes |  Yes |  No |  For more information, see Referential Integrity Management for DB2, Locking Support on DB2, and Commit/Rollback Support on DB2.  
DB2 Everplace |  Yes |  Yes |  Yes |  No |    
EDB |  No |  Yes |  Yes |  No |    
Informix |  Yes |  Yes |  Yes |  Yes |  For more information, see Locking Support on Informix and Transaction Control on Informix.  
Open Ingres |  Yes |  Yes |  Yes |  Yes |  For more information, see Locking Support on Ingres and Transaction Control on Ingres.  
MS-SQL Server |  Yes |  Yes |  Yes |  No |  For more information, see Locking Support on Microsoft SQL Server and Transaction Control on Microsoft SQL Server.  
MS-SQL Server Mobile/Compact |  Yes |  Yes |  Yes |  No |    
MySQL |  No |  Yes |  Yes |  No |  For more information, see Referential Integrity Management on MySQL.  
ODBC |  No |  Yes |  Yes |  No |  For more information, see Referential Integrity Management on ODBC.  
Oracle |  No |  Yes |  Yes |  No |    
Oracle Lite |  No |  Yes |  Yes |  No |    
PostgreSQL |  Yes |  Yes |  Yes |  No |   
Rdb |  Yes |  Yes |  Yes |  No |  For more information, see Locking Support on Rdb, Commit/Rollback Support on Rdb, and Transaction Control on Rdb.  
RMS |  No |  Yes |  No |  No |  For more information, see Database Integrity Support on RMS and Database Integrity Support on RMS.  
SAP HANA |  Yes |  Yes |  Yes |  No |  For more information, see Data Integrity in SAP HANA.  
Sequential |  No |  No |  No |  No |  For more information, see Database Integrity Support on SEQ.  
solidDB |  No |  Yes |  Yes |  No |  For more information, see Database Integrity on solidDB.  
SQLite |  No |  Yes |  Yes |  No |  For more information, see Locking Support for SQLite.  
Sybase |  Yes |  Yes |  Yes |  No |  For more information, see Locking Support on Sybase and Transaction Control on Sybase.  
TXT |  No |  No |  No |  No |    
  
Table 2. Rules for Primary and Candidate Keys Connector |  Must be contiguous |  May overlap |  Primary key mandatory 1 |  Candidate keys mandatory  
---|---|---|---|---  
DB2 |  No |  |  Yes |    
DB2 Everyplace |  No |  |  |    
EDB |  No |  Yes |  No |    
Informix |  No |  Yes |  No |    
Open Ingres |  No |  Yes |  Yes |    
MS-SQL Server |  |  Yes |  No |  No  
MS-SQL Server Mobile/Compact |  No |  Yes |  No |    
MySQL |  No |  Yes |  No |  No  
ODBC 2 |  |  |  |   
Oracle |  No |  Yes |  No |  No  
Oracle Lite |  No |  |  |    
PostgreSQL |  |  |  |    
QSAM |  No |  Yes |  No |  No  
Rdb |  No |  Yes |  No |  No  
RMS |  No |  No |  No |  No  
SAP HANA |  |  |  |    
Sequential |  No |  Yes |  No |  No  
Solid |  No |  Yes |  No |  No  
SQLite |  No |  Yes |  No |  N/A  
Sybase |  |  |  |    
Text |  No |  Yes |  No |    

**Related Information**  

[commit](commit.md "Commit a transaction to a DBMS or path.")

rollback

____________________

1|  Several DBMSs do not require primary keys, but they are required by Uniface  
---|---  
2|  See your DBMS documentation  
---|---