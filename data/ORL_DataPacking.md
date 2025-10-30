[📋 Table of Contents](../toc.md)

---

# ORL Data Packing

Oracle Lite supports more data types (storage formats) than Oracle supports. Uniface does not support these additional data types.

Table 1. Mappings Between Uniface Packing Codes and Oracle Lite Storage Formats Uniface Data Type | Uniface Packing Code | Oracle Storage Format  
---|---|---  
String |  C1-4000 |  CHAR  
String | VC1-4000  | VARCHAR  
String | C41-32700  | LONG VARCHAR  
String | VC41-32700  | LONG VARCHAR  
String | C32701-... | CLOB  
String | VC32701-... | CLOB  
String | SC1-... | CLOB  
String | R1-4000  | RAW(1-4000)  
String | VR1-4000  | VARBINARY(1-4000)  
String | R4001-32700  | LONG RAW  
String | VR4001-32700  | LONG RAW  
String | R32701-...  | BLOB  
String | VR32701-...  | BLOB  
String | SR1-...  | BLOB  
Numeric | C1-31  | DECIMAL  
Numeric | C32  | FLOAT  
Numeric | N1-31  | DECIMAL  
Numeric | N32  | FLOAT  
Numeric | P1-16  | DECIMAL  
Numeric | Q1-16  | DECIMAL  
Numeric | F4  | FLOAT  
Numeric | F8  | DOUBLE PRECISION  
Numeric | G8  | DOUBLE PRECISION  
Numeric | I1-2  | SMALLINT  
Numeric | I3-4  | INT  
Numeric | I8  | DECIMAL(20)  
Money | M1,M4,M6  | DECIMAL(20),(22),(12)  
Money | M2-3,M5,M7-8  | DOUBLE PRECISION  
Float. | F4  | FLOAT  
Float. | F8  | DOUBLE PRECISION  
Float. | G8  | DOUBLE PRECISION  
Boolean | B1-8  | CHAR  
Time | T1-8  | TIME  
Date | D1-16  | DATE  
Datetime | E1-16  | TIMESTAMP  

**Related Information**  

Packing Codes

Storage Formats