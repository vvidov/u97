[📋 Table of Contents](../toc.md)

---

# TXT

The TXT connector enables you to read and write comma-separated or fixed-length text files. It can be used to exchange data between Uniface and external tools such as spreadsheet applications. 

Connector Feature |  Description  
---|---  
Mnemonic: |  TXT  
Supported Version: |  U1.0 and U2.0 on Windows, Unix, and OpenVMS. For the most current information, see the Platform Availability Matrix.  
Supported utilities |  None  
SQL  |  Not supported.   
Stored procedures  |  Not supported.   
Unicode  |  Supported  
  
## Restrictions

![Note icon](../images/note_icon.gif)Note: The TXT connector is not a normal DBMS connector, so database-related functionality is not supported. 

For example, the TXT connector:

  * Stores everything in a character string format. 

  * Does not update or delete existing recordsit can only read them, and append new records. 

  * Does not manage fields. When you create a table at run time, the TXT connector creates a text file to which all of your records are sequentially added. 

  * Does not maintain keys or create indexes, and ignores the rules for primary and candidate keys. However, the default Proc in a Store trigger attempts to validate a key, and detects occurrences that do not comply, so validation code may need to be deleted from the default Proc. 

  * Does not support the selectdb Proc statement or where clause. If either of these statements is used, the TXT connector ignores it. 

  * Does not support referential integrity or locking. You cannot use Proc statements that lock occurrences, such as read/lock and reload. 

![Caution icon](../images/caution_icon.jpg)Caution:

It is strongly recommended that you do not use text files for Uniface system information because no locking is available at any time, and you cannot update or delete any records. In addition, text files should be used by single users only. 

**Subtopics**

  * [Configuring the TXT Connector](TXT_Configuring.md)  
To configure the TXT connector and data access, edit the application assignment file.
  * Entity Definitions for TXT Files  
The TXT connector stores entity data in a character string format and it does not support conversion of binary data. Thus, to produce a file that is correctly formatted for the external tool that will use the data, you need to ensure that the corresponding Uniface entity definition, including its fields and interfaces, are correctly defined. 
  * Support for Unicode in TXT Connector  
The TXT U2.0 connector supports Unicode. It is possible to specify different types of Unicode encoding in the same application.
  * [TXT Connector Options](TXT_ConnectorOptions.md)  
You can assign connector options by setting USYS$TXT_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.
  * [TXT Data Packing](TXT_DATA_TYPES.md)  
Uniface maps Uniface packing codes in the fixed part of the record to character string versions of the packing code. It writes fields in the variable part of the record in their conceptual format. However, the TXT connector does not support conversion of binary data, so only String-based packing codes (known as Text packing codes) should be used in the variable part of a record.
  * Data Access with TXT  
The TXT connector reads and writes files that are defined in entity-to-connector assignments in the application assignment file.
  * Environment Considerations for TXT  

  * Table and Record Management on TXT  

  * [TXT Connector Error Messages](TXT_ERROR_MESSAGES.md)  
Operating system-specific error numbers are available via $dberror. For an explanation of error numbers which might be returned, see your operating system documentation.

**Related Information**  

[DBMS Connector Overview](DBMS_ReferenceInformation.md "This section provides an overview of supported functionality and limitations for all DBMS connectors.")