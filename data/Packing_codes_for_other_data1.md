[📋 Table of Contents](../toc.md)

---

# Packing Codes for Other Data

String, Image, and Raw data can be mapped to a variety of packing codes, including W for Unicode characters.

The following tables show the packing codes that can be used for this data and the default packing codes per data type. Any of the packing codes might be converted to a more optimum storage format by the DBMS connector interface. For more information, see the relevant connector documentation for your DBMS. 

Uniface data type  |  Default packing code   
---|---  
Image  |  R   
Raw  |  R   
String  |  C40   
  
Table 1. String, Raw, and Variable Packing Codes. 

When a packing code is used without a length or *, Uniface assumes the default length, which is shown in parentheses following the packing code. 

 |  |  Uniface Data Types   
---|---|---  
Uniface Packing Code |  Explanation |  S  |  R  |  I   
C (C40), C1-C*  | Character string |  Y  |  Y  |  Y   
R (R40), R1-R*  |  Binary (raw)  |  Y  |  Y  |  Y   
S (S40), S1-S*  |  Character string  |  Y  |  Y  |  Y   
SC (SC40),SC1 SC*  |  Segmented character string  |  Y  |  Y  |  Y   
SR (SR40), SR1-SR*  |  Segmented binary (raw)  |  Y  |  Y  |  Y   
SU (SU40), SU1-SU*  |  Segmented TRX character string  |  Y  |  Y  |  Y   
U (U40), U1-U*  |  TRX character string  |  Y  |  Y  |  Y   
VC (VC40), VC1-VC*  |  Variable-length character string  |  Y  |  Y  |  Y   
VR (VR40), VR1-VR*  |  Variable-length binary (raw)  |  Y  |  Y  |  Y   
W | Unicode characters |  Y  |  |   
  
Use the String data type for characters in any supported character sets. For more information, see [Meta Character Sets](Character_sets_IS.md "Meta character sets are used for translating installable character sets and defining translation tables. In earlier versions of Uniface, meta character sets were used as internal character sets instead of Unicode.").

Use the Raw data type for fields containing raw data that should not be converted or processed. For example, raw is the data type to use for pictures and sound. If the underlying DBMS does not support the storage format determined by the packing code, the DBMS connector maps the information to the most suitable alternative. 

Use the Image data type for fields that contain images from the database, glyphs, disk files, or third-party filters. 

## Limitations

  * No arithmetic operations can be applied to this kind of data. 

  * You cannot use a retrieve profile for unlimited variable-length fields or for fields with the U packing codes. 

  * You cannot use an unlimited variable-length field or a Raw field as a key. 

**Subtopics**

  * [Character Packing Code (C)](Character_packing_code_C.md)  
The C packing code is used for String data types. 
  * Wide Character Packing Code (W)  
The W (wide character) packing code is used for Unicode characters.
  * Variable-Length Packing Codes  
Variable-length packing codes work with databases that support a VARCHAR data type. They make it possible to store only the data, and not the trailing spaces that would be added for a fixed-length field.
  * Segmented Fields: String Packing Codes (SC and SU)  
Segmented fields provide an alternative storage method for large amounts of data that would be impractical to store in a normal database column. Large data objects can include audio- and video clips, or objects that functionally belong to other applications but are under the control of Uniface. Such objects are referred to as Binary Large Objects (BLOBs). 
  * TRX Character Packing Codes (U, VU, and SU)  
The U, VU, and SU packing codes should be specified for any data that is to be stored in the Uniface transfer format (TRX). TRX is not used in Uniface 9, so these packing codes are only available to ensure compatibility with older applications.

**Related Information**  

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")