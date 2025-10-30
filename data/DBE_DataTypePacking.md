[📋 Table of Contents](../toc.md)

---

# DBE Data Packing

DB2 Everyplace does not support all the data types (storage formats) that UDB DB2 supports, so data types must be carefully chosen when UDB DB2 is used as the server database. Otherwise, it may not be possible to use some tables on the mobile device. 

Using the DB2 Everyplace database on both the mobile device and the server ensures that all tables are available on both platforms, and makes synchronization is easy.

If you use DB2 UDB for the server database, you must ensure that the DB2 database uses only storage formats that are fully supported, or that can be mapped to DB2 storage formats during synchronization. 

Table 1. Supported Storage Formats for DBE Storage Format  |  Description   
---|---  
Blob | Binary large object.  
Char  |  Character fields are fixed-length fields that can contain any ASCII character. They have a maximum length of 32767 bytes and are left-justified.   
Date  |  Date fields contain dates. Dates contain a value for days (range 01 through 31), a value for months (range 01 through 12), and a value for years (range 0001 through 9999).  Uniface Date formats allocated to a Datetime packing code have no time component. These are mapped to the DB2 Timestamp data type. If no time is available with a date record, 00:00:00.000000 will be added by default.   
Decimal  |  Decimal fields contain packed decimal numbers with an implied decimal point. The position of the decimal point is determined by the scale of the number. The maximum length is 31 digits.   
Int | Integers are four-byte signed integers with a precision of 31 bits. This allows a range of -2,147,483,648 through 2,147,483,647.   
SmallInt  |  Small Integers are two-byte signed integers with a precision of 15 bits. This allows a range of -32,768 through 32,767.   
Time  |  Time fields contain times. Times consist of a two-byte value for hours (range 01 through 24), a two-byte value for minutes (range 0 through 59) and a two-byte value for seconds (range 0 through 59).  Uniface Time formats allocated to a Datetime packing code have no date component. These are mapped to the DB2 Timestamp data type. If time is recorded without date information, Uniface automatically adds the date understood by DB2 as the base date, that is, 01/01/0001.   
Timestamp  |  Timestamp fields contain combined date and time values. A timestamp field contains seven components (year, month, day, hour, minute, second, and microsecond).   
Varchar  |  Varchar is a variable-length string. The maximum length is 32,767 bytes, of which the first two bytes are used for the length of the field. In all other respects, Varchar fields are the same as Char fields.   
  
When a DB2 Everyplace table is synchronized with a UDB DB2 server, the following mappings are used: 

Table 2. Mappings between UDB DB2 and DB2 EveryplaceDB2 UDB | DB2 Everyplace  
---|---  
BigInt | VarChar  
Double | VarChar  
Float | VarChar  
Graphic | VarChar  
Long VarChar | VarChar  
Real | VarChar  
VarChar for Bit Data | Blob so this is NOT the same as a BLOB in DB2 UDB  
  
The following DB2 UDB storage formats cannot be mapped to DBE and are not supported:

  * Blob (n[K|M|G]) 

  * Clob (n[K|M|G]) 

  * DBCLOB

  * Char for Bit Data

  * Datalink 

  * XML 

  * Graphic

Table 3. Mappings Between Uniface Packing Codes and DB2 and DBE Storage FormatsUniface Data Type | Uniface Packing Code |  DB2 Everyplace Storage Format | DB2 UDB Storage Format  
---|---|---|---  
String  | C1-C254 | Char  | Char   
String  | C255-3999  | VarChar  | VarChar   
String  | C4000-C32700 | VarChar  | Long VarChar   
String  | C32701-...  | Blob  | Clob   
String  | SC1-...  | Blob  | Clob   
String  | R1-4000  | Char  | VarChar for Bit Data, or Graphic   
String  | R4001-32700  | Char  | Long VarChar for Bit Data, or Long VarGraphic   
String  | R32701-...  | Blob  | Blob, or DBClob   
String | W1-4000  | Char  | Char   
String | W41-32700  | VarChar  | VarChar   
String | W32701-...  | Blob  | Clob, or DBClob  
String | SW1-...  | Blob  | Clob, or DBClob  
Numeric  | C1-31  | Decimal  | Decimal   
Numeric  | C32  | Decimal (N31)  | Float   
Numeric  | N1-31  | Decimal  | Decimal   
Numeric  | N32  | Decimal (N31)  | Float   
Numeric  | P1-15  | Decimal (N3-31)  | Decimal (N3-31)   
Numeric  | P16  | Decimal (N31)  | Float   
Numeric  | Q1-15  | Decimal (N3-31)  | Decimal (N3-31)   
Numeric  | Q16  | Decimal (N31)  | Float   
Numeric  | F4  | Decimal (N31)  | Float   
Numeric  | F8  | Decimal (N31)  | Double   
Numeric  | G8  | Decimal (N31)  | Double   
Numeric  | I1-2  | Smallint  | Smallint   
Numeric  | I3-4  | Int  | Int  
Numeric |  I8  | Decimal (N20)  | Decimal (N20)   
Float  | F4  | Decimal (N31)  | Float   
Float | F8  | Decimal (N31)  | Double   
Float | G8  | Decimal (N31)  | Double   
Date |  D, D1-D13 | Date (minimum year: 0001, maximum year: 9999)  | Date  

**Related Information**  

Storage Formats

Packing Codes

[DB2 Data Packing](DB2U_DATA_TYPES.md "Uniface data types and packing codes are mapped to DB2 storage formats.")