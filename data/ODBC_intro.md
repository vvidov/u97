[📋 Table of Contents](../toc.md)

---

# ODBC

The ODBC DBMS connector enables you to integrate ODBC databases with Uniface. 

Connector Feature |  Description  
---|---  
Mnemonic |  OD0, OD1, OD2  
Supported version |  For the supported platforms and product versions, see the Platform Availability Matrix.  
Supported utilities |  Create Table is supported. Load Definitions and Create Scripts are not supported.  
SQL support |  Supported.   
Stored procedures support |  Not supported.   
Network: |  You can use the network capabilities of the Uniface Application Server or of the DBMS, if supported. Refer to your DBMS documentation for network capabilities.   
  
**Subtopics**

  * [ODBC Connector Options](ODBC_ConnectorOptions.md)  
You can assign connector options by setting USYS$ODx_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.
  * Database Access on ODBC  

  * Referential Integrity Management on ODBC  

  * [Data Retrieval on ODBC](ODBC_DATA_RET_CONSID.md)  

  * SQL Support on ODBC  

  * [ODBC Data Packing](ODBC_DATA_TYPES.md)  

  * ODBC Configuration Utility  

  * Configuring ODBC  
Use the Uniface ODBC configuration file generator to generate the ODBC settings required for your assignment file.

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")