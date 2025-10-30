[📋 Table of Contents](../toc.md)

---

# Sequential

The SEQ DBMS connector enables you to integrate Sequential databases with Uniface. 

Connector Feature |  Description  
---|---  
Mnemonic |  SEQ  
Supported version |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  None  
SQL support |  Not supported.   
Stored procedures support |  Not supported.   
  
**Subtopics**

  * [Environment Considerations for SEQ](Sequential_files_driver_NETWORK_CONSID.md)  

  * [Database Access on SEQ](Sequential_files_driver_LOGON_PATH.md)  

  * [Record Management on SEQ](Sequential_files_driver_TABLE_MGT.md)  

  * [Database Integrity Support on SEQ](Sequential_files_driver_REF_INTEGRITY_MGT.md)  

  * [Data Retrieval on SEQ](Sequential_files_driver_DATA_RET_CONSID.md)  
When opening sequential files, Uniface attempts to establish both read and write access. If this fails, Uniface opens them with read-only access. Users can read data, but any attempt to update the data causes the appropriate warning or error message to be returned. 
  * [Data Packing for SEQ Connector](Sequential_files_driver_DATA_TYPES.md)  
There are no field data types or packing codes in the same way as for a field-level DBMSdata is simply stored as entered. 
  * [Operating System Error Messages](Sequential_files_driver_ERROR_MESSAGES.md)  

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")