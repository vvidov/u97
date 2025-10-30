[📋 Table of Contents](../toc.md)

---

# Microsoft SQL Server Mobile/Compact Edition

The Microsoft SQL Server Mobile connector enables you to integrate Microsoft SQL Server Compact and Microsoft SQL Server Mobile databases with Uniface.

The MS SQL Server Mobile/Compact is intended for use on mobile devices and embedded systems. MS SQL Server Compact databases can be synchronized with a regular MS SQL Server database. 

MS SQL Server Compact is also available for Windows Workstation, with the same limited functionality as on the mobile devices. However, it cannot be used to synchronize with an MS SQL Server Compact database on a Mobile device because it does not support _publications_. The Express editions of MS SQL Server also do not support this.

Connector Feature |  Description |  Details  
---|---|---  
Mnemonic: |  MSM |   
Supported Version: |  Windows Mobile platforms. For the supported platforms and product versions, see the Platform Availability Matrix. |  Supported versions of the database: 

  * MS SQL Server Mobile 3.0 
  * MS SQL Server Compact Edition 3.1 
  * MS SQL Server Compact 3.5 

SQL Scripts |  Not supported |  MSM databases should not be used as a repository, so no SQL scripts are provided. User data tables are created on the fly.  
Supported utilities |  None |  Create Table, Create Script and Load Definitions are not supported on MSM  
Database Access |  $MSM {=} MSM:\PathToSdfFile | | MSMPassword |  [Database Access on MSM](MSM_DataAccess.md "A Microsoft SQL Server Mobile/Compact database is a file with extension .sdf that resides on your Windows Mobile device in its file system. In the connect string in the assignment file, you specify this file name.")  
Environment Considerations |  Merge Replication is supported to synchronize an MSM database with an MS SQL Server database; RDA (Remote Data Access) is not supported.  Triggers and Stored Procedures do not exist in an MS SQL Server Mobile database.  |  MS SQL Server Mobile supports RDA, but it is deprecated. You can use Merge Replication instead.   
  
**Subtopics**

  * [MS SQL Server Mobile/Compact Installation](MSM_Installation.md)  
A version of MS SQL Server Compact is pre-installed on Windows Mobile 6 devices, but must be manually installed on Windows Mobile 5.
  * [Database Access on MSM](MSM_DataAccess.md)  
A Microsoft SQL Server Mobile/Compact database is a file with extension .sdf that resides on your Windows Mobile device in its file system. In the connect string in the assignment file, you specify this file name.
  * [MSM Connector Options](MSM_ConnectorOptions.md)  
You can assign connector options by setting USYS$MSM_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 
  * [Data Packing for MSM](MSM_DataPacking.md)  
MS SQL Server Mobile / Compact databases operate entirely in Unicode, so there is no support for the CHAR, VARCHAR and TEXT data types. The NCHAR, NVARCHAR and NTEXT data types must be used instead. 
  * [Merge Replication](mergeReplication.md)  

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")