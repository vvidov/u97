[📋 Table of Contents](../toc.md)

---

# ODBC Data Packing

The Uniface ODBC configurator determines what storage format (data type) the DBMS supports. For any format the DBMS does not support, the connector uses the default storage format. For more information about the storage formats used by ODBC, see your DBMS documentation and your ODBC documentation. 

Table 1. Mappings Between Uniface Packing Codes and ODBC Storage Formats Uniface Packing Code |  ODBC Storage Format  
---|---  
C1-C*  | SQL_WVARCHAR SQL_VARCHAR  SQL_WCHAR SQL_CHAR   
VC1-VC*  | SQL_WVARCHAR SQL_VARCHAR  SQL_WCHAR SQL_CHAR   
SC1-SC*  | SQL_WLONGVARCHAR SQL_LONGVARCHAR SQL_WVARCHAR SQL_VARCHAR  SQL_WCHAR SQL_CHAR   
U1-U*  | SQL_WVARCHAR SQL_VARCHAR  SQL_WCHAR SQL_CHAR   
VU1-VU*  | SQL_WVARCHAR SQL_VARCHAR  SQL_WCHAR SQL_CHAR   
SU1-SU* 2 | SQL_WLONGVARCHAR SQL_LONGVARCHAR SQL_WVARCHAR SQL_VARCHAR  SQL_WCHAR SQL_CHAR   
R1-R*  |  SQL_BINARY   
SR1-SR* 2 | SQL_LONGVARBINARY SQL_VARBINARY  SQL_BINARY   
VR1-VR*  | SQL_VARBINARY  SQL_BINARY   
I1  | SQL_TINYINT 2 SQL_SMALLINT  SQL_INT  
I2  | SQL_SMALLINT  SQL_INT  
I3  | SQL_INT   
I4  | SQL_INT   
I8  | SQL_BIGINT   
M1-M8  | SQL_DOUBLE   
N1-N32  | SQL_NUMERIC  SQL_DECIMAL  
F4  | SQL_REAL  SQL_FLOAT   
F8  | SQL_DOUBLE  SQL_FLOAT   
D1-D16  | SQL_TYPE_DATE SQL_DATE   
E1-E16  | SQL_TYPE_TIMESTAMP SQL_TIMESTAMP   
T1-T16  | SQL_TYPE_TIME  SQL_TIME   
B1-B8  | SQL_BIT   
  
## Overflow Tables

The following Uniface packing codes require an overflow table when a large amount of data is inserted into the field: 

  * C*

  * VC*

  * U*

  * VU*

  * R*

  * VR*

**Related Information**  

Storage Formats

Packing Codes

____________________

1|  For multiple data types, if the first one is not supported by the data source, or the precision is not sufficient, or the user removed it from the data type configuration file, the second one is considered; if none is available, SQL_CHAR or SQL_VARCHAR is used.  
---|---  
2| Refer to the [mapping](mapping.md "Use specific data mapping of version U3.0") connector option for exceptions.  
---|---