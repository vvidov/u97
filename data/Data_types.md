[📋 Table of Contents](../toc.md)

---

# Data Types

Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage. 

Each database and programming language, including Uniface Proc, has its own data type definitions. Uniface uses mappings, known as packing codes, to map Uniface scalar data types to DBMS-specific data types (known as storage formats).

## DBMS Data Types

Most DBMS manufacturers use the term data type to describe the different types of data storage format which they support. Data types such as Char, Number, and Date are very DBMS-specific because: 

  * Different DBMS vendors can use different names for the same data types, or the same name for different data types. 

  * Some DBMSs do not support all the data types available in Uniface. 

  * Different DBMS vendors can implement the actual storage of the same data types in different ways. 

For example, a Date data type in Sybase is called Datetime, and a Date data type in ORACLE is called Date. Sybase stores dates as 8-byte combined Date and Time fields, comprising a 4-byte time integer and a 4-byte date integer, measuring the number of days and the time of day since January 1, 1900. ORACLE stores dates as combined Datetime fields in the format dd-mm-yy hh:nn AM (or PM). 

## Uniface Scalar Data Types

Uniface scalar data types are matched to storage formats via packing codes. For more information, see Storage Formats and Packing Codes.

Table 1. Uniface Scalar Data Types Data Type |  Code |  Allowed Values |  Remarks  
---|---|---|---  
boolean |  B |  T or F |  For more information, see [boolean](DataTypeBoolean.md "Uniface data type specifying a Boolean value of T or F.").  
date |  D |  Integer representing a date in the format ccyymmdd |  For more information, see [date](DataTypeDate.md "Uniface data type specifying a sequence of numbers representing a date, in the format ccyymmdd.").  
datetime |  E |  Integer representing a date and time in the format ccyymmddhhnnss |  Combined date and Time. For more information, see [datetime](DataTypeDatetime.md "Uniface data type specifying a sequence of numbers representing a date and time, in the format ccyymmddhhnnsstt.").  
float |  F |  Number with a floating decimal point |  Floating decimal point to allow high precision data and calculations. For more information, see [float](DataTypeFloat.md "Uniface data type specifying a number with a floating decimal point.").  
image |  I |  Binary data for an image |  For more information, see [image](DataTypeImage.md "Uniface data type containing binary data.").  
lineardate |  LD |  Integer from 0 through 3652425 |  Linear Date represents a number of days. For more information, see [lineardate](DataTypeLineardate.md "Uniface data type specifying an integer representing a number of days.").  
lineardatetime |  LE |  Number from 0 through 10000 |  Linear Date and Time represents a number of days. Partial days (hours, minutes, seconds) can be expressed as a fraction of a day. For more information, see [lineardatetime](DataTypeLinearDatetime.md "Uniface data type specifying a number of days, including fractions of days.").  
lineartime |  LT |  Integer from 0 through 24 |  Linear Time represents a number of hours. For more information, see [lineartime](DataTypeLineartime.md "Uniface data type specifying an integer representing a number of hours.").  
numeric |  N |  Number to a maximum of 9 decimal places, including +, -, and decimal point . |  For more information, see [numeric](DataTypeNumeric.md "Uniface data type specifying a number to a maximum of 9 decimal places, including +, -, and decimal point .").  
raw |  R |  Binary data |  For more information, see [raw](DataTypeRaw.md "Uniface data type containing binary data.").  
string |  S |  Any characters in the UTF-8 character set, or an empty string. |  For more information, see [string](DataTypeString.md "Uniface data type specifying a sequence of characters that is treated as text.").  
time |  T |  Integer representing a date in the format hhnnss |  For more information, see [time](DataTypeTime.md "Uniface data type specifying a sequence of numbers representing a time, in the format hhnnss.").  
xmlstream |  XM |  Well-formed XML data |  For more information, see [xmlstream](DataTypeXmlstream.md "Uniface data type containing well-formed XML.").  
  
For more information, see Uniface Data Types.

**Related Information**  

Storage Formats

Packing Codes