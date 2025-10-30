[📋 Table of Contents](../toc.md)

---

# Rdb Data Packing

Table 1. Mappings Between Uniface Packing Codes and Rdb Storage Formats Uniface  |  Rdb   
---|---  
B1-B4  |  Char   
C1-C32  |  Char   
C33-C*  |  Varchar   
D, D1-D12  |  Date VMS   
D13  |  Date ANSI   
E, E1-E10  |  Date VMS   
E11  |  TIMESTAMP(0)   
E12  |  TIMESTAMP(1)   
E13  |  TIMESTAMP(2)   
F, F8  |  Double   
F4  |  Float   
I1  |  Tinyint   
I2  |  Smallint   
I3, I4  |  Integer   
I8  |  Bigint   
M1-M4  |  Double   
N1-N4  |  Smallint   
N5-N9  |  Integer   
N10-N16  |  Bigint   
N17-N32  |  Double   
(N)C1-4  |  Smallint   
(N)C5-9 |  Integer  (N)Cn = Numeric data type packed with C packing code.   
(N)C10-16  |  Bigint   
(N)C17-32  |  Double   
O1-O4  |  Smallint   
O5-O9  |  Integer   
O10-O16  |  Bigint   
O17-O32  |  Double   
P1-P2  |  Smallint   
P3-P5  |  Integer   
P6-P8  |  Bigint   
Q1-Q2  |  Smallint   
Q3-Q5  |  Integer   
Q6-Q8  |  Bigint   
R1-R32  |  Char   
R33-R*  |  Varchar   
SC1-SC*  |  Byte varying   
SR1-SR*  |  Byte varying   
SU1-SU*  |  Byte varying   
T, T1-T3  |  Date VMS   
T4  |  TIME(0)   
T5  |  TIME(1)   
T6  |  TIME(2)   
U1-U32  |  Char   
U33-U*  |  Varchar   
VC1-VC*  |  Varchar   
VR1-VR*  |  Varchar   
VU1-VU*  |  Varchar   
  
Table 2. Rdb Storage Formats Storage Formats  |  Description   
---|---  
Char  |  Specify Char when character fields with a fixed length are required. ASCII characters or any byte value (0 through 255) may be stored. Char fields have a minimum length of 0 and maximum length of 16,383 bytes (Uniface maps anything over 32 bytes to Varchar).   
Varchar  |  Specify Varchar when a variable-length field is required. Varchar fields, like Char fields, are ASCII characters or any byte value (0 through 255). Choose this storage format when the expected length of your data may vary considerably such as in a name field when the same field can be used, for example, for JJB Inc. as International Sub-Oceanic Refuse Engineering Corporation.  Uniface automatically treats Char fields (C) as Varchar if they are longer than 32 characters. Varchar fields have a minimum length of 0 and maximum length of 16,383 bytes.   
Byte varying  |  Byte-varying fields are segmented string fields. This is a storage format that allows you to store unstructured data, such as images and voice data in variable-length fields made up of segmented strings. The maximum length of each segment is 64 KB. A Byte varying field contains the address of the list of segments that contain the data. It is not possible to specify a retrieve profile for a Byte varying field.   
Tinyint  |  Tinyint is a one-byte signed integer storage format that will allow whole numbers between -2  7  and (2  7  )-1. Data is stored as a binary 8-bit representation.   
Smallint  |  A Smallint is a two-byte integer storage format that will allow whole numbers between -2  15  and (2  15  )-1. Data is stored as a binary 16-bit representation.   
Integer  |  An Integer storage format is for numbers between -2  31  and (2  31  )-1. Storage size is four bytes. Data is stored as a binary 32-bit representation.   
Bigint  |  A Bigint storage format is for numbers between -2  63  and (2  63  )-1. Storage size is eight bytes. Data is stored as a binary 64-bit representation.   
Float  |  Float is a storage format for four-byte, floating point numbers with a precision of up to seven decimal digits. Positive and negative numbers are allowed, as well as numbers with exponential components.   
Double  |  Double is a storage format for eight-byte, floating point numbers with a precision of up to 15 decimal places. Positive and negative numbers are allowed, as well as numbers with exponential components.   
Date VMS  |  Date VMS fields are eight-byte Datetime fields that contain the elapsed time in hundredths of a second, since 17-NOV-1858 00:00:00.00.  If no time is available with a date field, 00:00:00 will be added by default. If time is recorded without date information, Uniface automatically adds the date that Rdb understands as zero, that is, 17-NOV-1858.   
Date ANSI  |  The Date ANSI storage format is used to store date information in the format YYYY-MMM-DD. Uniface passes the Date ANSI storage format to Rdb as an ASCII string, for example, 1993-AUG-27.   
  
## TIME(0), TIME(1) and TIME(2)

These storage formats specify the time in 24 hour format and contain the following Time fields: hour, minute, second, and fraction of a second. The format, shown in the following table, depends on the fractional precision specified. Uniface passes the Time data type to Rdb as an ASCII string. 

Table 3. Rdb Time Storage Formats Storage format  |  Format   
---|---  
TIME(0)  |  HH:MM:SS   
TIME(1)  |  HH:MM:SS.C   
TIME(2)  |  HH:MM:SS.CC   
  
## TIMESTAMP(0), TIMESTAMP(1) and TIMESTAMP(2)

These storage formats combine the date and 24 hour time in the following Datetime fields: year, month, day, hour, minute, second, and fraction of a second.The format, shown in the following table, depends on the fractional precision specified. Uniface passes the Timestamp data type to Rdb as an ASCII string. 

Table 4. RDB timestamp storage formats Storage format  |  Format   
---|---  
TIMESTAMP(0)  |  YYYY-MM-DD:HH:MM:SS   
TIMESTAMP(1)  |  YYYY-MM-DD:HH:MM:SS.C   
TIMESTAMP(2)  |  YYYY-MM-DD:HH:MM:SS.CC   
  
## Char and Varchar Formats in Existing Tables

Be careful when using existing tables, because the Char and Varchar formats can contain more data than Uniface can handle for these formats. 

**Related Information**  

Storage Formats

Packing Codes