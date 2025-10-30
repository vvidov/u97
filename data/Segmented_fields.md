[📋 Table of Contents](../toc.md)

---

# segmented fields

Specify whether segmented fields will be stored to large object data types or to overflow tables.

USYS$Mnemonic_PARAMS = segmented fields : on | off

USYS$Mnemonic_PARAMS = blobs : on | off

DB2 only: USYS$Mnemonic_PARAMS = segmented fields : enabled | disabled

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector version U3.x |  DB2 |  USYS$DB2_PARAMS  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
MySQL connector |  MQL |  USYS$MQL_PARAMS  
PostgreSQL connector |  PGS |  USYS$PGS_PARAMS  
  
## Description

If not specified, the default is on (enabled).

![Note icon](../images/note_icon.gif)Note: The options segmented fields and blobs are functionally identical. If both are specified, the last one specified is used. For example, if you specify blobs:on, segmented fields: disabled, this is equivalent to blobs:off.

## DB2

This setting controls whether segmented fields will be stored in a single Varchar field, or in BLOB fields (CLOB fields on iSeries). 

## MSS and MQL

When enabled, maps all packing codes with prefix S (SC, SR, SU) to large object data types. This option defaults to on (enabled). When disabled, Uniface uses the overflow tables. 

**Related Information**  

[DB2 Data Packing](DB2U_DATA_TYPES.md "Uniface data types and packing codes are mapped to DB2 storage formats.")

[Data Packing for Microsoft SQL Server](MSS_DATA_TYPES.md "Uniface packing codes are mapped to MS SQL storage formats \(data types\).")

[MySQL Data Packing](MySQL_DATA_TYPES.md)