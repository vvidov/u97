[📋 Table of Contents](../toc.md)

---

# Rdb

The Rdb DBMS connector enables you to integrate Rdb databases with Uniface. 

Connector Feature |  Description  
---|---  
Mnemonic |  RDB  
Supported version |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  All. Create Table, Create Scripts, and Load Definitions are all supported.  
SQL support |  Supported.   
Stored procedures support |  Supported using stored proc nohalt  
  
**Subtopics**

  * Environment Considerations for Rdb  

  * [Rdb Connector Options](RdB_DRIVER_OPTS.md)  
You can assign connector options by setting USYS$RDB_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.
  * Database Access on Rdb  

  * Referential Integrity Management on Rdb  

  * [Data Retrieval on Rdb](RdB_DATA_RET_CONSID.md)  

  * [Rdb Data Packing](RdB_DATA_TYPES.md)  

  * Rdb Migration/Conversion Support  
A number of connector options with their short format were already present in the U2.x connectors. The meaning of these connector options (N, W, D, O, C, A, S, U, and E) has not changed. However, they must now conform to new syntax rules. 

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")