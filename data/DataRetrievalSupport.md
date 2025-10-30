[📋 Table of Contents](../toc.md)

---

# Data Retrieval Support

In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases. 

  * Most databases support stepped hitlists to improve performance. 

  * For some databases, the use of selectdb functions may be restricted, depending on the DBMS data type of the field. 

  * The offset option of the read Proc statement is not supported by all connectors. 

  * Record-level databases do not support the where, order by, and u_where arguments to the read statement or the Retrieve Sequential trigger.

For more information, see read and selectdb. For details about the data retrieval support provided by specific connectors, see the following table. 

Table 1. Data Retrieval Support Connector |  Stepped hitlist? |  where   |  order by |  u_where   |  offset |  selectdb |  Retrieve Sequential Trigger |  Details  
---|---|---|---|---|---|---|---|---  
DB2 |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  For more information, see Data Retrieval on DB2.  
DB2 Everyplace |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |   
EDB |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |   
Informix |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |  For more information, see Data Retrieval on Informix.  
Open Ingres |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |    
LDAP |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |  For more information, see Data Storage and Retrieval on LDAP and Map LDAP Entries to Uniface Entities.  
MS-SQL Server |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  For more information, see Data Retrieval on Microsoft SQL Server.  
MS-SQL Server Compact/Mobile |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |    
MySQL |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  For more information, see Data Retrieval on MySQL.  
ODBC |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |  For more information, see Data Retrieval on ODBC.  
Oracle |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  For more information, see Data Retrieval on Oracle.  
Oracle Lite |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  Yes |    
PostgreSQL |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |   
Rdb |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  |  For more information, see Data Retrieval on Rdb.  
RMS |  Yes |  No |  Yes |  Yes |  No |  Yes |  No |  For more information, see Data Retrieval on RMS.  
SAP HANA |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  For more information, see Data Retrieval in SAP HANA.  
SEQ |  No |  No |  Yes |  Yes |  No |  Yes |  No |  For more information, see Data Retrieval on SEQ.  
solidDB |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  |  For more information, see Data Retrieval on solidDB.  
SQLite |  Yes 1 |  Yes |  Yes |  Yes |  Yes |  Yes |  Yes |  For more information, see Data Retrieval on SQLite and Locking Support for SQLite.  
Sybase |  Yes |  Yes |  Yes |  Yes |  No |  Yes |  No |  For more information, see Data Retrieval on Sybase.  
TXT |  No |  No |  No |  No |  No |  No |  |   

**Related Information**  

read

u_where

selectdb

Data Retrieval

Stepped Hitlists

[Data Paging in Web Applications](DataPaging.md "Data paging is a mechanism for grouping records retrieved from a database into discrete chunks \(data pages\), each one displaying a limited number of records. It limits the number of records fetched from the database, even when a large number of records match the query, thereby providing better performance.")

____________________

1|  By default, stepped hitlists are disabled. For more information, see Locking Support for SQLite.  
---|---