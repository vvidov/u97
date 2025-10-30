[📋 Table of Contents](../toc.md)

---

# EDB Data Packing

Table 1. Supported Storage Formats for EDBStorage Format | Maximum Size | Packing Code | Uniface Data Type  
---|---|---|---  
CEVT_BLOB  | 8000  | R  | Raw, Image   
CEVT_BOOL  | 1  | B4  | Boolean   
CEVT_FILETIME  | 8  | E15  | Datetime, Date, Time   
CEVT_I2  | 2  | I2  | Numeric   
CEVT_UI2  | 2  | I2, I4  | Numeric   
CEVT_I4  | 4  | I4  | Numeric   
CEVT_UI4  | 4  | I4, I8  | Numeric   
CEVT_AUTO_I4  | 4  | I4  | Numeric   
CEVT_AUTO_I8  | 8  | I8  | Numeric   
CEVT_R8  | 8  | F8  | Floating Point   
CEVT_LPWSTR  | 4000 UTF16 chars  | W, C  | String   
CEVT_STREAM |  32MB  | SR, SC, SW  | Raw, String, Image   
CEVT_RECID  | 16 |  I16  | Numeric   
  
The maximum record size is 8K, whereby only the first 256 bytes of fields of type CEVT_STREAM are counted, since the rest of the data is stored external to the record.

## Date and Time Data

The dates that can be stored in a property (field) of type CEVT_FILETIME must be between 2-jan-1753 and 31-dec-9999. 

The E15 packing code corresponds to the Windows FILETIME structure of size 8. All D, T and E packing codes are mapped to the E15 packing code. For the Date data type, the time part of is set to 00:00:00, and for the Time data type, the date part is set to 1-jan-1753.

## Numeric Data

Fields of type CEVT_AUTO_I4 and CEVT_AUTO_I8 can not be assigned a valuewhen a new record is created, EDB automatically assigns these fields a number, starting at 1 (they are unsigned). 

There can be only one CEVT_AUTO_Ix field in any database (entity), and it usually functions as the primary key. Therefore, when inserting a new record, set this field to zero to avoid a conflict with an existing record.

Fields of type CEVT_RECID can be assigned a value only when inserting a new record; its value cannot be updated. If you assign NULL or zero, EDB automatically assigns a 128-bit row identifier known as a CEGUID. 

## Raw and String Data

Fields of type CEVT_BLOB, CEVT_LPWSTR and CEVT_STREAM are all variable length; there is no fixed length equivalent. Therefore, the V prefix to packing codes such as VC, VW, VR is unnecessary; VC, VW and VR are equivalent to C, W and R respectively. 

The CEVT_BLOB is stored inside the record entirely, so it corresponds much more closely to a Binary data type, a data type called BINARY or CHAR FOR BINARY DATA in other databases. 

Segmented fields are supported using the CEVT_STREAM data type, not the CEVT_BLOB as one might expect. The value of properties of type CEVT_STREAM is not written in the record in its entirety. Only the first 256 bytes are stored in the record, and the rest is stored externally. This behavior is mapped within Uniface to the concept of segmented fields. 

Fields with packing code C and W are mapped by the driver to properties of type CEVT_LPWSTR. Properties of this type store UTF16 (Unicode), so it is preferable to use packing code W rather than C. 

The same is not true for SC and SW packing codes. The driver maps these to properties of type CEVT_STREAM, which is can be used for both text and binary data. In the case of packing code SC, the property value will be stored in the code page specified by [$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code."), and in the case of packing code SW, the value will be stored in UTF16. 

Fro databases in volume \pim.vol, for example the Contacts Database, SC is used code because the Notes of the contacts are stored by the system in a CEVT_STREAM property in the Windows code page, that is, in $DEF_CHARSET. 

**Related Information**  

Storage Formats

Packing Codes

Wide Character Packing Code (W)