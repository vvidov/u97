[📋 Table of Contents](../toc.md)

---

# DBMS Connector Limits

Each database can impose restrictions on the size, number or length of tables, records, fields, keys, and indexes.

For the most accurate information for your database and version, consult the respective DBMS documentation.

Table 1. Connector Limits. 

All lengths are in bytes, unless otherwise indicated.

Connector |  Record Length |  Fields per Record |  Fields per Key |  Number of Indexes |  Key Length |  Field Length |  Row Length |  Field & Table Name Length  
---|---|---|---|---|---|---|---|---  
DB2 1 |  32,677 |  1012 |  16 |  |  |  |  |  30  
DB2 Everyplace |  32,677 |  256 |  8 |  15 |  |  |  64 KB |  128  
EDB |  8192  (Max volume size: 64 MB) |  1024 |  16 |  15 |  512 |  8000 |  8192 |  128  
Informix OL |  32,511 |  |  16 |  100 |  255 |  32,511 |  |  18  
Informix SE |  32,511 |  |  8 |  100 |  120 |  32,511 |  |  18  
Open Ingres |  2000 |  256 |  32 |  |  2000 |  |  |    
MS SQL Server |  80002 or 20 MB3 |  1024 |  16 |  249 |  900 |  8060 2 |  1800 4 |  30 5  
MS SQL Server Mobile /Compact |  8060  |  1024 |  16 |  249 |  512 |  8060  |  |    
MySQL 6 |  |  |  |  |  |  |  |    
Oracle |  8192 or 2GB-17 |  1000 |  16 |  unlimited |  8192 |  8 |  |    
Oracle Lite |  8192 |  254 |  16 |  |  8192 |  8 |  |   
PostgreSQL6 |  |  |  |  |  |  |  |   
Rdb |  16,383  |  Unlimited |  Unlimited |  Unlimited |  Unlimited |  16,383  |  |  31  
RMS |  8192 |  |  8 |  254 |  255 |  |  |    
Sequential |  8192 |  N/A |  N/A |  N/A |  N/A |  |  |    
SAP HANA |  1 TB9 |  1000 |  |  1023 per table |  500 (UTF8) |  |  32 KB9 |  32   
solidDB |  1/3 of database block size 10 or 2GB-1 7 |  |  Unlimited |  Unlimited |  1/3 of database block size 10 |  Unlimited |  |  Unlimited  
SQLite11 |  8192 or 2GB-1 7 |  2000 |  N/A |  Unlimited |  109 |  109 |  109 |  106  
Sybase |  1800 12 |  250 |  16 |  250 |  255 |  8000 13 |  |    
Text |  8192 |  |  |  |  |  8192 |  |    

____________________

1|  Additional restrictions apply. For more information, see DB2 Limits.   
---|---  
2|  When using overflow tables, or 4000 bytes when nls is also enabled. For more information, see nls.  
---|---  
3|  The maximum record length for SQL Server is 20 MB, without the Uniface overflow mechanism. or 10 MB when nls is enabled.  If every field in a record is a VARCHAR and contains all 8000 bytes, then the maximum record length is (8060/3) * 8000 = 21488000 bytes. Values for the connector option record size above 8000 will be ignored. For more information, see record size. For more information, consult the SQL Server documentation: Maximum Capacity Specifications for SQL Server.aspx) and documented limitations in Row-Overflow Data Exceeding 8 KB .aspx).  
---|---  
4|  With mapping setting 1. 8000 (or 4000 with nls) with mapping setting 2.  
---|---  
5|  30 with mapping setting 1, 128 with mapping setting 2.  
---|---  
6|  See your database documentation.  
---|---  
7|  This database does not have a record size limit, so the connector imposes one. For entities with unlimited variable length fields (C*, VC*), the limit is 8KB. For entities with only fixed length fields the maximum record size is 2GB-1. For more information, see Variable-Length Packing Codes.  
---|---  
8|  Dependent on the storage format  
---|---  
9|  32 KB (UTF8) for fixed part of records containing Uniface variable length fields. Unlimited for records without Uniface variable length fields   
---|---  
10|  Unless BLOBs are present in the record. For mor information about block size, see the IBM solidDB documentation  
---|---  
11|  These are large limits. For more information, see the SQLite documentation.  <  
---|---  
12|  Configurable. For more information, see row limit.  
---|---  
13|  Except Text and Image  
---|---