[📋 Table of Contents](../toc.md)

---

# RMS Data Packing

Record Management Systems (RMS) manages records and not fields. Therefore, field data types are not the same as a field level DBMS-like Rdb. 

Although RMS handles data on record level, RMS recognizes data types for index keys because it has to know how to sort the data which you are indexing. These are known as index key types. 

Uniface packing codes are mapped to suitable RMS index key types where possible. These index key types are _fully supported_. Where it is not possible to map the packing code to a suitable index key type, Uniface maps it to the string index key type, in which case the index key type is _partially supported_. 

RMS performs string sorts on all partially supported index keys. This means that although a sort is carried out, it is not useful. For example, RMS sorts binary date data (for example, packing code D3) as though it were a string. 

The table displays how Uniface packing codes are mapped to RMS storage formats: 

Table 1. Mappings Between Uniface Packing Codes and RMS Storage Formats  Uniface Packing Code |  RMS index Key Type   
---|---  
B1-B4  |  XAB$C_STG   
C1-C*  |  XAB$C_STG   
D, D1  |  (XAB$C_STG)   
D2  |  XAB$C_STG   
D3  |  (XAB$C_STG)   
D4  |  XAB$C_STG   
D5  |  (XAB$C_STG)   
D6  |  XAB$C_STG   
D7  |  (XAB$C_STG)   
D8  |  XAB$C_STG   
D9  |  (XAB$C_STG)   
D10  |  XAB$C_STG   
D11  |  (XAB$C_STG)   
E, E1, E3-E7  |  (XAB$C_STG)   
E2  |  XAB$C_BN8   
F  |  XAB$C_STG   
F4, F8  |  (XAB$C_STG)   
I1  |  (XAB$C_STG)   
I2  |  XAB$C_IN2   
I3  |  (XAB$C_STG)   
I4  |  XAB$C_IN4   
I8  |  XAB$C_IN8   
M1-M4  |  (XAB$C_STG)   
N1-N32  |  (XAB$C_STG)   
(N)C1 -32  |  XAB$C_STG  (N)C n = Numeric data type packed with C packing code.   
P1-P8  |  (XAB$C_STG)   
Q1-Q8  |  XAB$C_PAC   
R1-R*  |  (XAB$C_STG)   
SC1-SC*  |  (XAB$C_STG)   
SR1-SR*  |  (XAB$C_STG)   
SU1-SU*  |  (XAB$C_STG)   
T, T1-T2  |  XAB$C_STG   
T3  |  (XAB$C_STG)   
U1-U*  |  (XAB$C_STG)   
VC1-VC*  |  (XAB$C_STG)   
VR1-VR*  |  (XAB$C_STG)   
VU1-VU*  |  (XAB$C_STG)   
(XAB$C_STG) =  |    
  
Table 2. RMS Index Key Types Data type  |  Desciption   
---|---  
XAB$C_STG  |  Left-justified string of unsigned 8-bit bytes. May be split into and up to eight nonadjacent segments.   
XAB$C_IN2  |  Signed 2-byte integer.   
XAB$C_IN4  |  Signed 4-byte integer.   
XAB$C_IN8  |  Signed 8-byte integer.   
XAB$C_BN8  |  Unsigned 8-byte integer.   
XAB$C_PAC  |  Packed decimal string. Sign contained in first four bits of the last (or highest) addressed byte.   
  
## Retrieving on RMS Indexes

Uniface packing codes which are mapped to partially supported RMS index key types are sorted as strings. Due to the surprising nature of these sorts. It is not recommend that you define such a field as a key field. 

## Compound Keys

RMS only supports a compound key for string data types, (XAB$C_STG). Therefore, Uniface must use the string data type for compound keys, even though the data types of the individual fields may be fully supported key types. The result is that the compound index becomes a partially supported index type if the data types of the individual fields are not strings. 

This can have a strange effect on how the index is sorted for each field. You will also find that retrieving on these fields does not always work as required. 

![Note icon](../images/note_icon.gif)Note:  Only use fields in compound keys which Uniface maps to the fully supported RMS string index key type (XAB$C_STG). 

## Retrieve Profiles

Retrieving data on a field with a partially supported RMS index key type can only work if the retrieve profile is an exact match. Retrieving with wildcards on such fields cannot work because Uniface cannot know how the data is sorted in the indexit is the index which is used for the purposes of the selection. Generating the correct DML is impossible, therefore. 

## Warning in Message Frame

Uniface issues a warning in the message frame whenever you open or create a table in RMS which contains partially supported index types. Note that this also occurs when a field in a compound key is not mapped to a (fully supported) string index key type. 

**Related Information**  

Storage Formats

Packing Codes