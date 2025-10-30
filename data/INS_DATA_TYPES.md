[📋 Table of Contents](../toc.md)

---

# Ingres Data Packing

In the following table, (N)Cn denotes Numeric data types with a C packing code.

Table 1. Mappings Between Uniface Packing Codes and Ingres Storage Formats Uniface Packing Code  |  Ingres Storage Formats  
---|---  
B1-B4  |  Char   
C1-C32  |  Char   
C33-C2000  |  Varchar   
C*  |  Varchar   
D, D1-D11  |  Date   
E, E1-E7  |  Date   
F, F8  |  Float   
F4  |  Float4   
I1, I2  |  Smallint   
I4  |  Integer   
I8  |  Float   
M1  |  Decimal (20, 2)   
M2-M3, M5  |  Money   
M4  |  Decimal (20, 4)   
M6  |  Decimal (12, 4)   
N1-N2  |  Decimal (2-3)   
N3-N4  |  Decimal (4-5)   
N5-N9  |  Decimal (6-10)   
N10-N32  |  Decimal (11-31)   
(N)C1-2  |  Decimal (1-2)   
(N)C3-4  |  Decimal (3-4)   
(N)C5-9  |  Decimal (5-9)   
(N)C10-32  |  Decimal (10-31)   
O1-O2  |  Decimal (3-4)   
O3-O4  |  Decimal (5-6)   
O5-O9  |  Decimal (7-6)   
O10-O32  |  Decimal (12-32)   
P1  |  Decimal (3)   
P2  |  Decimal (5)   
P3-P5  |  Decimal (7-11)   
P6-P8  |  Decimal (13-17)   
Q1  |  Decimal (3)   
Q2  |  Decimal (5)   
Q3-Q5  |  Decimal (7-11)   
Q6-Q8  |  Decimal (13-17)   
R1-R2000  |  Byte Varying   
R*  |  Varchar   
SC1-SC*  |  Long Varchar   
SR1-SR*  |  Long Byte   
SU1-SU*  |  Long Varchar   
T, T1-T3  |  Date   
U1-U32  |  Char   
U33-U2000  |  Varchar   
U*  |  Varchar   
VC1-VC2000  |  Varchar   
VC*  |  Varchar   
VR1-VR2000  |  Varchar   
VR*  |  Varchar   
VU1-VU2000  |  Varchar   
VU*  |  Varchar   
  
The following table is intended as a guide, not a complete discussion of Ingres storage formats. If you have any doubts about the exact requirements in your environment, refer to your Ingres user documentation. Uniface does not support mappings to Ingres storage formats that are not documented here.

Table 2. Ingres Storage Formats Storage Format  |  Description  
---|---  
Char  |  Char is the storage format for ordinary printable character fields containing non-numerical data. Uniface Char fields that are greater than 32 bytes are mapped to the Varchar storage format.   
Varchar  |  Varchar fields are of varying length and can be used for any combination of printable and nonprintable characters, numbers and symbols. No trailing spaces are stored with the data. All fields (apart from fields defined as SR1-SR*, SC1-SC* and SU1-SU*) defined with a size greater than 2000 bytes are mapped to Varchar.   
Smallint  |  Smallint is the storage format used for whole numbers from -32,768 through 32,767. Smallint has a storage size of two bytes.   
Integer  |  Integer is the storage format used for whole numbers from -2,147,483,648 through 2,147,483,647. Integer has a storage size of four bytes.   
Float and Float4  |  Float is the storage format used for positive and negative numbers with decimal points, and numbers that are in a scientific notation. Float4 fields have a storage size of four bytes and, within Uniface, they provide a precision of seven digits. Float fields have a storage size of eight bytes and an accuracy within Uniface of 16 digits.   
Date  |  Date is the storage format used for Uniface date and time fields. Data in the Date storage format is stored as a character string. Ingres adds the default base date of 1 January, 1582, when storing a time without a date. Ingres adds the default time 00:00:00, when storing a date without a time.  Linear dates are stored as a Date field with a base date of 1 January, 1582. Ingres can only store dates in the range 1582 through 2382. The maximum linear date is 800 years and 365 days.   
Money  |  This is the storage format for any decimal currency values. You cannot store currency symbols or commas in the Money storage format. The maximum size is 12 digits before the decimal and two digits after. Money data is stored as a double-precision floating point number of eight bytes.   
Decimal  |  Decimal is the storage format used for numeric data types, with a maximum of 31 digits. The maximum scaling for storage format Decimal is 31 digits. To define a field that can store negative values containing 31 digits, define that field as N32 in Uniface.  For example, if your Ingres DBMS contains a field defined as DECIMAL(10,3), the precision is 10 and the scaling is 3, and the possible values you can store for this field are as follows: 

  * 1234567890.123 
  * -123456789.123 
  * 1234567.12 
  * 123.1 

Byte Varying, Long Byte and Long Varchar  | Pre-U3.0 INS connectors mapped UNIFACE fields defined as Raw to Varchar in the DBMS, these are now mapped to Byte Varying and Long Byte.  The Byte Varying storage format contains a length indicator stored along with the data. The maximum length of a field is 2000 bytes for the Byte Varying storage format.  The Long Byte storage format is a fixed-length binary storage format, used for Raw fields that are larger than 2000 bytes. The Long Byte storage format pads out data with zeros when stored. The maximum length of a field for Long Byte is 2 gigabytes.  The Long Varchar is a variable-length storage format, used for character fields that are larger than 2000 bytes.  The Long Byte and Long Varchar storage formats are also used for segmented fields that are less than 2000 bytes in size. The following restrictions are applicable to Long Byte and Long Varchar storage formats:

  * They cannot be part of a table key
  * They cannot be part of a secondary index
  * They cannot be used in the order by clause
  * They cannot be used in a stored procedure