[📋 Table of Contents](../toc.md)

---

# Oracle Data Packing

Table 1. Mappings Between Uniface Packing Codes and Oracle Storage FormatUniface Packing Codes | Oracle Storage Format  
---|---  
B1-B4 | Char  
C1-C255 | Char  
C256-C2000 | Varchar2  
C2001-Cn | CLOB  
C* | CLOB  
D | Date  
D1-D13 | Date  
E | Date  
E1-E13 | Date  
F4, F8 | Number  
I1-I8 | Number  
M1-M4 | Number  
N1-N32 | Number  
(N)C1-32 | Number Numeric data type packed with C packing code.  
O1-O32 | Number  
P1-P16 | Number  
Q1-Q16 | Number  
R1-R255 | Raw  
R256-Rn | BLOB  
R* | BLOB  
SC1-SCn | CLOB  
SC* | CLOB  
SR1-SRn | BLOB  
SR* | BLOB  
SU1-SUn | CLOB  
SU* | CLOB  
SW*  | NCLOB  
T | Date  
T1-T3 | Date  
U1-U255 | Char  
U256-U2000 | Varchar2  
U2001-Un | CLOB  
U* | CLOB (BLOB if binary length ID is used)  
VC1-VC2000 | Varchar2  
VC2001-VCn | CLOB  
VC* | CLOB (BLOB if binary length ID is used)  
VR1-VR255 | Raw  
VR256-VRn | BLOB  
VR* | BLOB  
VU1-VU2000 | Varchar2  
VU2001-VUn |  CLOB  
VU* | CLOB (BLOB if binary length ID is used)  
VW1-VW2000  | Nvarchar2  
VW2001-VWn | NCLOB  
VW*  | BLOB  
W1-W255 | Nchar  
W256-W2000 | Nvarchar2  
W2001-Wn | NCLOB  
W* | BLOB  
Y1.0-Y32.9 | CLOB (BLOB if length > 255)  
Z | CLOB (BLOB if length > 255)  
  
Table 2. Oracle Storage Formats. 

The table describes Oracle storage formats, but is only intended as a guide and is not a complete description of Oracle storage formats. If you are in any doubt about the exact requirements of your environment, see your Oracle documentation. 

Storage Format | Description  
---|---  
CHAR | The Char storage format is used to store fixed-length character strings. You may specify up to a maximum of 255 bytes for a Char column (the default length is one byte). When storing Char columns, Oracle pads them out with blanks to their maximum length. When it compares two Char column values, Oracle uses blank-padded comparison semantics. The character set used by the database is defined at the time the database is created.  
VARCHAR2 | The Varchar2 storage format is used to store variable-length character strings. You may specify up to a maximum of 4000 bytes for a Varchar2 column (the default length is one byte). Oracle uses variable-length storage techniques when it stores values in Varchar2 columns. When it compares two Varchar2 column values, Oracle uses non-padded comparison semantics.  
NCHAR |  is a fixed length data type that can be used to store NLS or multibyte character set data. The maximum size is 2000 bytes per row or 2000 characters.   
NVARCHAR2 | The NVarchar2 storage format is used to store variable-length NLS or multibyte character set data.   
NUMBER | Number is a storage format for fixed and floating point numbers. The values you can store range from -9.99...* 10 125  through 9.99...* 10 125 , and can have a maximum length of 38 significant digits. Uniface allows you to specify non-default decimal characters by setting the Oracle parameter NLS_NUMERIC_CHARACTERS (for example, if you want to use a character other than the period (.) to represent the decimal point). This does not change the way Uniface interprets and presents numeric values, except in the sql Proc instruction, the SQL Workbench and the read where Proc instruction.  
DATE | The Date storage format is used to store point-in-time values, which consist of both a date and a time. The values which can be stored in a Date field range from Jan 1, 4712 BC 00.00.00 through Dec 31, 4712 AD 23.59.59. If no time is available with a value to be stored in the Date storage format, Uniface adds the default time of 00:00:00. If time is recorded without date information, Uniface adds the NULL date of 01011900 (1 January, 1900). Arithmetic functions with Date are possible.  Uniface allows you to specify non-default date formats by setting Oracle parameters such as NLS_DATE_FORMAT. This does not change the way Uniface interprets and presents Date values, except in the sql Proc instruction, the SQL Workbench and the read where Proc instruction.  
LONG | The Long storage format is used to store variable-length character data to a maximum length of two gigabytes. The following restrictions apply when using the Long storage format:

  * An Oracle table may contain only one Long or Long Raw column.
  * Stored procedure arguments cannot be declared using the Long storage format.
  * Long and Long Raw columns cannot appear in integrity constraints (except for NOT NULL).
  * Long columns cannot be indexed.
  * Long columns cannot appear in the where clause, the order by clause, nor in SQL functions, expressions and conditions.
  * Segmented read is possible with Long columns, but segmented write is not.
  * When you use the sql Proc statement or the SQL Workbench to retrieve Long data, it is truncated at 42 bytes. To avoid this truncation, use a Uniface entity that maps to the table and do a normal retrieve of the entity.

Uniface uses the Long storage format in the following circumstances:

  * When a field is defined in Uniface as having data type S with packing code C, VC, U, or VU, and that field exceeds the maximum length of the Varchar2 storage format, Uniface uses the Long storage format. Uniface cannot store or retrieve values which exceed the length defined for the field in the application model. This restriction is not enforced by Oracle, however, as Long columns do not have a declared maximum length.
  * For variable-length fields. If you define a variable-length field in Uniface, it is stored in a Long or Long Raw column of an overflow table (this is according to Uniface's own variable-length techniques).

To access a Long column in an existing database, you must use the S data type and the VC* packing code.  
RAW | The Raw storage format is used to store binary data which Oracle does not convert or interpret. You may specify a length up to a maximum of 255 bytes for a Raw column.  
Long Raw | The Long Raw storage format is used to store large amounts of binary data which Oracle does not convert or interpret. You can store up to 2 gigabytes (the theoretical limit) of data in a Long Raw column. The ways in which Uniface uses the Long Raw storage format, and the limitations which apply to its use are the same as those described for the Long storage format. To access a Long Raw column in an existing database, you must use the R data type and the VR* packing code.  
CLOB and BLOB | These are used to store CLOB and BLOB data, respectively, where Uniface fields are defined with data type S and packing code SC. When you define fields with the segmented packing code SC, Uniface can store data to a maximum length of 4 gigabytes. These fields are treated like any other except that they may not be used in a condition, either explicitly, through a u_where or where Proc, or implicitly, by entering data in a CLOB or BLOB field before requesting a retrieve.  
NCLOB |  (National Character Large Object) is an Oracle data type that can hold up to 4 GB of character data. It's similar to a CLOB, but characters are stored in a NLS or multibyte national character set.   
ROWID | Rowids are the physical addresses of rows in the database. Uniface uses Rowids because they are the fastest way to access individual rows. This speed of access becomes particularly important when Uniface must address a row several times in quick succession (for example, the first time to select a row with its Rowid, the second time to lock that row and the third time to update that row). Uniface uses Rowids automatically. It is neither necessary or possible to define the Rowid pseudo column of a table in the application model. Entities that are accessed through Oracle Gateway products use Rowids that vary from zero through 255 bytes. Uniface cannot currently handle variable-length Rowids but the disable rowid connector option can be set so that the connector can handle these entities.  
MLSLABEL and Raw RAW MLSLABEL | These two storage formats are only available with Trusted Oracle and are therefore not supported by Uniface.  
  
## Connector Options Affecting Data Storage

When set, the following connector options affect data storage:

  * [map fixed length to variable](map_fixed_length_to_variable.md "Map all character strings to Varchar2. Do not use Char.")all fields that would normally be mapped to the Char storage format are instead mapped to the Varchar2 storage format.

  * [disable segmented fields](disable_segmented_fields.md "Disable BLOB support. Map fields with segmented interface into the variable portion of the record.")Uniface transparently maps fields with segmented packing codes into the variable portion of the record, using Uniface's own variable-length techniques. 

  * varchar2_4kfields from C2001 through C4000 are mapped to Varchar2 instead of to Clob, and fields with packing code W2001 through W4000 are mapped to NVarchar2 instead of NClob.

**Related Information**  

Storage Formats

Packing Codes