[📋 Table of Contents](../toc.md)

---

# Data Packing  in SAP HANA

Uniface packing codes are mapped to SAP HANA storage formats (data types).

Table 1. Uniface to SAP HANA Storage Formats Uniface Packing Code |  SAP HANA Storage Format  
---|---  
B1-B3  |  _CHAR_ 1  
B, B4-B8  |  TINYINT  
C1-C2000 |  _CHAR_ 1 or _NCHAR_ 2  
C2001-C5000 |  VARCHAR or NVARCHAR2  
C5001-Cn |  CLOB or NCLOB2  
C* |  VARCHAR (5000) or NVARCHAR(5000)2  
D1-D11  |  DATE   
D13 |  DATE   
E, E14 |  TIMESTAMP   
E1-E16  |  TIMESTAMP   
F4  |  REAL   
F, F8  |  FLOAT   
I (Mapped to I2) |  SMALLINT   
I1  |  TINYINT   
I2  |  SMALLINT   
I3-I4  |  INTEGER   
I8  |  BIGINT  
J1-J32 |  DECIMAL   
M1-M8 (Mapped to N31) |  DECIMAL   
N, N20  |  DECIMAL   
N1-N32  |  DECIMAL  
O1-O32 |  DECIMAL  
P1-P16 |  DECIMAL  
Q1-Q8  |  DECIMAL  
R1-R2000  |  _BINARY_ 1  
R2001-R5000  |  VARBINARY  
R50001-Rn |  BLOB  
R* |  VARBINARY(5000)   
SC1-SC*  |  CLOB or NCLOB2  
SR |  BLOB   
SU |  BLOB   
SW |  NCLOB  
T (Mapped to T1) |  TIME   
T1-T3  |  TIME  
T5-T7  |  TIMESTAMP  
T7-T16  |  TIME  
U1-U2000  |  _CHAR_ 1 or _NCHAR_ 2  
U2001-U5000 |  VARCHAR or NVARCHAR2  
U5001-Un |  CLOB or NCLOB2  
U* |  NVARCHAR(5000)  
VC1-VC5000  |  VARCHAR or NVARCHAR2  
VC5001-VCn |  CLOB or NCLOB2  
VR1-VR5000  |  VARBINARY   
VR5001-VRn |  BLOB  
VU1-VU5000  |  VARCHAR  
VU5001-VUn |  CLOB  
VU*  |  VARCHAR(5000)  
VW1-VW5000 |  NVARCHAR  
VW5001-Vn |  NCLOB  
W1-W2000 |  NCHAR1  
W2001-W5000 |  NVARCHAR  
W5001-Wn |  NCLOB  
W* |  NVARCHAR(n)  
  
Notes:

  1. The CHAR, NCHAR, and BINARY storage formats are not native SAP HANA data types, but they are recognized by SAP HANA. 

  2. If the nls connector option is enabled. 

## SAP HANA Storage Formats

The following SAP HANA data types re not supported by the HAN connector:

  * ALPHANUM
  * SHORTTEXT
  * DOUBLE
  * SMALLDECIMAL
  * SECONDDATE 
  * TIMESTAMP 

The following table is intended as a guide, not a complete discussion of SAP HANA storage formats. If you are in any doubt about the exact requirements in your environment, see the SAP HANA documentation for more information. 

Table 2. Supported SAP HANA Storage Formats Storage format |  Description  
---|---  
**Character string storage formats**  
CHAR |  The CHAR(n) data type specifies a fixed-length ASCII character string, where n indicates its length and is an integer between 1 and 2000.   
NCHAR |  The NCHAR(n) data type specifies a fixed-length Unicode character string, where n indicates its length and is an integer between 1 and 2000.   
VARCHAR  |  The VARCHAR(n) data type specifies a variable-length ASCII character string, where n indicates the maximum length and is an integer between 1 and 5000.   
NVARCHAR |  The NVARCHAR(n) specifies a variable-length Unicode character set string, where n indicates the maximum length and is an integer between 1 and 5000.   
**Numeric storage formats**  
DECIMAL  |  Numeric is a numerical storage format for exact numbers between -10 38  and 10 38 -1. Uniface only supports this data type with a precision of up to N32.   
INTEGER  |  The INTEGER storage format is used for integers between - 2,147,483,647 and 2,147,483,647 inclusive. The storage size is four bytes. No decimal places or fractions are allowed, but negative numbers are permitted and all arithmetic functions are possible.   
TINYINT  |  The TINYINT storage format is used for 8-bit unsigned integers. The minimum value is 0 and the maximum value is 255. Negative numbers, fractions, and decimals are not allowed. The storage size of TINYINT fields is one byte.   
SMALLINT  |  The SMALLINT storage format is used for 16-bit signed integers. The minimum value is -32,768 and the maximum value is 32,767. Fractions and decimal places are not allowed. All arithmetic functions are possible. The storage size is two bytes.   
BIGINT |  The BIGINT storage format is used for 64-bit signed integers. The minimum value is -9,223,372,036,854,775,808 and the maximum value is 9,223,372,036,854,775,807.   
FLOAT |  The FLOAT(n) storage format specifies a 32-bit or 64-bit real number, where n specifies the number of significant bits and can range between 1 and 53.  
REAL |  The REAL storage format specifies a single-precision 32-bit floating-point number.   
**Date and time storage formats**  
DATE |  The DATE storage format consists of year, month, and day information to represent a date value.  
TIME  |  The TIME storage format consists of hour, minute, and second to represent a time value.   
TIMESTAMP |  The TIMESTAMP storage format consists of date and time information.  ![Note icon](../images/note_icon.gif)Note: Both date and time values _must_ be provided. Neither Uniface nor the DBMS generate values such as 00:00:00.  
**Binary and large object storage formats**  
BINARY |  The BINARY(n) data type is used to store binary data of a specified maximum length in bytes, where n indicates the maximum length and is an integer between 1 and 2000.  
VARBINARY  |  The VARBINARY(n) data type is used to store binary data of a specified maximum length in bytes, where n indicates the maximum length and is an integer between 1 and 5000.   
BLOB |  The BLOB storage format is used to store large binary data.   
CLOB |  The CLOB storage format is used to store large ASCII character data.   
NCLOB |  The NCLOB storage format is used to store a large Unicode character object.