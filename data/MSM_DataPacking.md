[📋 Table of Contents](../toc.md)

---

# Data Packing for MSM

MS SQL Server Mobile / Compact databases operate entirely in Unicode, so there is no support for the CHAR, VARCHAR and TEXT data types. The NCHAR, NVARCHAR and NTEXT data types must be used instead. 

![Tip icon](../images/tip_icon.jpg)Tip: If you are creating a new application, it is recommended that you only use the W packing code for all fields with character data, rather than the C packing code. 

Fields that are defined to use the C packing code must be translated from$DEF_CHARSET to UTF16 and vice-versa. Characters that do not exist in the codepage specified by $DEF_CHARSET cannot be converted: the substitution character will be retrieved/stored instead. To avoid this overhead and potential data loss, use the W packing code instead of the C packing code. 

When using Merge Replication, all CHAR, VARCHAR and TEXT fields in the SQL Server database are converted to NCHAR, NVARCHAR and NTEXT fields in the SQL Server Mobile / Compact database by the replication procedure. 

## Segmented Fields, BLOBs, and CLOBs

Segmented fields, BLOBs and CLOBs, are supported but there are some limitations imposed by MS SQL Server Mobile, which has limited support for BLOBs and CLOBs. When a segmented field has to be updated, the entire row must be removed and re-inserted with the modified data. This means that within the transaction, referential integrity may have to be violated by deletion of the record, and re-established after insertion at the end of the transaction. Also, a cascading delete of records in other tables may occur if such rules have been defined. 

Therefore, such referential integrity and cascading deletion rules must not exist in the database on the table that contains the BLOB or CLOB to be updated. In addition, because the entire row must be re-inserted, the driver needs the values of all the fields. So, none of the fields in the entity can be excluded from the field list, or the update will fail. Of course, if all segmented fields are themselves excluded and not updated, these restrictions do not apply. 

## MSM Packing Codes

Table 1. Uniface to MS SQL Server Mobile Storage FormatsUniface Packing Code | MS SQL Storage Format  
---|---  
B1-3  | NCHAR  
B, B4-8  | BIT  
C1-C4000  W1-W4000  | NCHAR   
VC1-VC4000  VW1-VW4000  | NVARCHAR   
C4001 C8000, C*  W4001 W8000  VC4001 - VC8000, VC*  VW4001 - VW8000  | NTEXT (CLOB)  The maximum length for an NCHAR and NVARCHAR field is 4000 characters. Larger fields are converted to NTEXT by MS SQL Server Mobile. This happens also when using Merge Replication and an (N)(VAR)CHAR field in SQL Server is larger than 4000 characters.   
D, D1-D13  | DATETIME   
E, E1-E14  | DATETIME   
F4  | REAL   
F, F8, G8  | FLOAT   
I1  | TINYINT  Packing code I1 is signed in Uniface and is mapped on data type 'TINYINT', which is a 1 byte, unsigned integer. Negative values are mapped to positive ones, from 255 down.   
I2  | SMALLINT   
I3  | INT   
I4  | INT   
I8  | BIGINT   
M1-M8  | MONEY   
N1-N32  | NUMERIC   
P1 - P16  | NUMERIC  
Q1 - Q16  | NUMERIC  
R1- R8000  U1- U8000  | BINARY   
W*  VR1 - VR8000, R*  VU1 - VU8000, U*  | VARBINARY   
R8001  U8001  | IMAGE (BLOB)  The maximum length for a BINARY and VARBINARY field is 8000 bytes. Larger fields are converted to IMAGE by MS SQL Server Mobile. This also happens when using Merge Replication and a (VAR)BINARY field in SQL Server larger than 8000 bytes. 8001 or higher actually exceeds the maximum row length, so it is not possible to define this in the Uniface model. To access these fields use segmented packing codes SR* or SU* instead.   
SC1-SC*  | NTEXT (CLOB)   
SW1-SW*  | NTEXT (CLOB)  
SR1-SR*  | IMAGE (BLOB)  
SU1-SU*  | IMAGE (BLOB)  

**Related Information**  

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")