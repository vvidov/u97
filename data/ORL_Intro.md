[📋 Table of Contents](../toc.md)

---

# Oracle Lite

The ORL (1.0) connector enables you to integrate Oracle Lite databases with Uniface.

The Oracle Lite database is intended for use on mobile devices. 

Connector Feature  |  Description  
---|---  
Mnemonic |  ORL  
Supported version |  Windows CE. For the supported platforms and product versions, see the Platform Availability Matrix.  
SQL scripts |  Not supported.  ORL databases should not be used as a repository, so no SQL scripts are provided. User data tables are created on the fly.  
Supported utilities |  None. Create Table, Create Script and Load Definitions are not supported.  
Environment considerations |  The supported Oracle Lite installation does not provide Windows Mobile 5.0 versions of DLLs and executables. See [Oracle Lite Installation Issues](ORL_Installation.md "To install Oracle Lite on a PDA, you must ensure that you have the correct version and patch level. You also need to ensure that you have specific Windows DLLS available on the PDA.")  
Restrictions |  Some Oracle database objects are not supported on Oracle Lite. See Oracle Lite Limitations  
Data types and packing |  Oracle Lite supports additional data types not supported on normal Oracle databases. Uniface does not support these additional data types. See [ORL Data Packing](ORL_DataPacking.md "Oracle Lite supports more data types \(storage formats\) than Oracle supports. Uniface does not support these additional data types.").  
  
**Subtopics**

  * Oracle Lite Limitations  

  * [Oracle Lite Installation Issues](ORL_Installation.md)  
To install Oracle Lite on a PDA, you must ensure that you have the correct version and patch level. You also need to ensure that you have specific Windows DLLS available on the PDA. 
  * [ORL Data Packing](ORL_DataPacking.md)  
Oracle Lite supports more data types (storage formats) than Oracle supports. Uniface does not support these additional data types.
  * [Oracle Lite Connector Options](ORL_ConnectorOptions.md)  
You can assign connector options by setting USYS$ORL_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 
  * [Creating Oracle Lite Databases on a PDA](ORL_creatingDatabasesOnPDA.md)  
Before using a Uniface application on Windows CE, you must create the Oracle Lite database files.

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")