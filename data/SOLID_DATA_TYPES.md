[📋 Table of Contents](../toc.md)

---

# solidDB Data Packing

The table describes how Uniface packing codes are mapped to solidDB storage formats 

Table 1. Mappings Between Uniface Packing Codes and solidDB Storage Formats  Uniface Packing Code  |  solidDB Storage Format  
---|---  
B |  Char   
B1-B5 |  Char   
C1-C... |  Char   
C*  |  Varchar   
C |  Char(32)For data types Floating Point and Numeric  
C1-C16 |  Double Precisionditto  
C17-C32 |  Char(32)ditto  
D  |  Date   
D1-D13 |  Date   
E  |  Timestamp   
E1-E14  |  Timestamp   
F  |  Char(32)   
F4,F8  |  Double Precision   
I |  Integer   
I1-I4  |  Integer   
I8  |  Double Precision   
M1-M8  |  Decimal (16.2)  
N |  Char(32)   
N1-N8  |  Integer  
N9-N16  |  Double Precision   
N17-N32  |  Char   
O |  Char   
O1-O9  |  Integer   
O10-O16  |  Double Precision   
O17-O32  |  Char   
P |  Integer   
P1-P5  |  Integer   
P6-P16  |  Double Precision   
Q |  Integer   
Q1-Q5  |  Integer   
Q6-Q16  |  Double Precision   
R1-R... |  Binary   
R*  |  Varbinary   
SC1-SC... |  Binary   
SR1-SR... |  Binary   
SU1-SU... |  Binary   
T  |  Time   
T1-T2  |  Time   
T3 |  Timestamp  
T4-T6  |  Time   
U1-U... |  Char   
U*  |  Varchar   
VC1-VC*  |  Varchar   
VR1-VR*  |  Varbinary   
VU1-VU*  |  Varchar   
VW1-VW... |  Wvarchar  
VW* |  Varbinary  
W1-W... |  Wchar  
W* |  Varbinary  
  
## Overflow Tables

For entities with only fixed length fields the maximum record size is 2GB-1. The maximum record size for entities that have variable-length fields is 8KB, the rest goes into the overflow table. 

![Note icon](../images/note_icon.gif)Note:  The overflow mechanism is a technical encoding for larger amounts of data, and is not transparent to other applications. For more information, see [Overflow Tables](Overflow_tables_using.md "In some circumstances, Uniface splits occurrences of entities, physically storing the entity occurrence in a base table and an overflow table. For every record at the model level, Uniface creates one record in the base table and as many records as needed in the overflow table.").

Entities that contain one of the following Uniface packing codes require both a standard table and an overflow table:

  * C* 

  * VC* 

  * U* 

  * VU* 

  * S* 

  * VS* 

  * R* 

  * VR* 

## solidDB Storage Formats

Table 2. solidDB Storage Formats Storage format |  Description  
---|---  
Binary |  The Binary storage format is used to store fixed-length binary data.  
Varbinary |  The Varbinary storage format is used to store variable-length binary data up to a maximum of two gigabytes. Use the Varbinary storage format when the length of your data can vary considerably. The storage size of a Varbinary field depends on its contents: if the field is empty, no space is used.   
Char |  The Char storage format is used to store fixed-length character strings. The storage size is equal to the length of the character string. Arithmetic with Char fields is impossible without first converting the data into a numerical format, even if the field contains only numeric data.   
Varchar |  Varchar storage format is used when the expected length of the data can vary considerably: in a name field for example, when the same field will be used to hold the values "JJB Inc." and "International Sub-Oceanic Refuse Engineering Corporation". The storage size of a Varchar field depends on its contents: if the field is empty, no space is used. Varchar fields, like Char fields, can be used for any combination of characters, numbers and symbols.   
Date |  The Date storage format is used to store date values of the form DDMMYYYY. The storage size is six bytes.   
Decimal |  The Decimal storage format is used to store values in the range 3.6e16 through -3.6e16. The precision of the Decimal type is 16 digits. The storage size is equal to the maximum number of digits plus two.   
Double Precision  |  The Double Precision storage format is used to store floating point values between -8.9884657e307 and 8.9884657e307. The precision of the Double data type is 15 digits. The storage size is eight bytes.   
Integer |  The Integer storage format is used to store integer values between -231 and 231-1. The storage size is four bytes. No decimal places or fractions are allowed, but negative numbers are permitted, and all arithmetic functions are possible.   
Time |  The Time storage format is used to store time values of the form HH:MM:SS. The storage size is six bytes.   
Timestamp |  The Timestamp storage format is used to store datetime values of the form DDMMYYYY HH:MM:SS, and has a storage size of 16 bytes. The value of day field must be in the range from 1 to the number of days in the month. The number of days in the month is determined from the values of the year and month fields and is 28, 29, 30, or 31. The value of the month field must be in the range 1 through 12. The value of the year field must be in the range 0 through 9,999.  Years are measured from 0 A.D. Some data sources do not support the entire range of years. The value of the hour field must be in the range 0 through 23. The value of the minute field must be in the range 0 through 59. The value of the second field must be in the range 0 through 59.   
Wchar |  The Wchar storage format is used to store fixed-length Unicode character strings.   
Wvarchar |  The Wvarchar storage format (for Unicode character strings) is used when the expected length of the data can vary considerably.  

**Related Information**  

Storage Formats

Packing Codes