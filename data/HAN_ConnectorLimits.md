[📋 Table of Contents](../toc.md)

---

#  Connector and DBMS Limits  for SAP HANA

The connector only supports row tables, not column tables.

Table 1. Connector and DBMS Limits Feature |  HAN Connector |  SAP HANA  
---|---|---  
Row length  |  32 KB (UTF8) for fixed part of records containing Uniface variable length fields1 |  1 TB  
 |  Unlimited for records without Uniface variable length fields 1 |  1 TB  
Entity name  |  32 bytes  |  127 characters  
Field name |  32 bytes  |  127 characters  
Fields in an entity |  Unlimited  |  1000  
Size of an index or key  |  500 bytes (UTF8)  |  1000 fields for primary key 16 fields for index or candidate key 16384 bytes for all keys and indexes together   
Number of indexes  |  |  1023 per table   

**Related Information**  

[DBMS Connector Limits](ConnectorLimits.md "Each database can impose restrictions on the size, number or length of tables, records, fields, keys, and indexes.")

____________________

1|  Uniface variable length fields are fields with packing codes C*, R*, W*, VC*, VR* or VW*, where the * indicates Uniface variable length.  
---|---