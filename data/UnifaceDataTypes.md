[📋 Table of Contents](../toc.md)

---

# Uniface Data Types

Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage. Uniface has scalar data types and reference data types. 

## Scalar Data Types

Scalar data types define single units of data, such as a number, date, or string of characters. When storing data, Uniface scalar data types are matched to DBMS-specific data types (known as storage formats) via packing codes.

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
  
## Reference Data Types

Reference data types define a pointer to a specific type of data structure held in memory; they do not contain the data itself.

Table 2. Reference Data Types Data Type |  Allowed Values |  Restrictions  
---|---|---  
entity |  All occurrences of the specified entity |  entity and occurrence are: 

  * Allowed only for parameters in operations or the Execute trigger
  * Not allowed in entries (global or local Proc modules) or global Procs. 

For more information, see [entity](EntityParam.md "Uniface data type for use in parameters.") and [occurrence](OccurrenceParam.md "Uniface data type for use in parameters.").  
occurrence |  Current occurrence of the specified entity  
handle |  Reference to a component instance |  Allowed only for variables and parameters, and for non-database fields. For more information, see [Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.") and [handle](DataTypeHandle.md "Uniface data type containing a single reference to a component instance, entity, occurrence, field, or OCX object.").  
struct |  Reference to a Struct; used for complex, dynamic data |  Allowed only for variables and parameters, and for partner operations. For more information, see [Structs](structs.md "A Struct is a tree-like data structure in memory that is used to dynamically manipulate complex data and transform it from or to XML or Uniface component data. Variables of type struct are used to access the Struct. Proc commands, access operators, and information functions enable you create, build, and manipulate the Struct.") and [struct](DataTypeStruct.md "Uniface data type containing an ordered collection of references to one or more Struct nodes.").  
  
## Any Data Type

The any data type is a special case in that container with this data type can be assigned a value of any other data type, at which point it takes on the data type of its value. 

The any data type can only be used in component variables, global variables, and entries (global or local Proc modules).

For more information, see [any](DataTypeAny.md "Uniface data type for any kind of data. It can only be used for the parameters of entries \(global or local Proc modules\) and component variable.").

## Specifying Data Types

When defining fields, global variables, and component variables you can select the data type in the Data Type field. 

In Proc, you can specify a data type when defining parameters and variables in params and variables blocks, or when defining a return value for a user-defined function (using returns). For example:

     operation doThis
      params 
        string pInput : IN
      endparms
      variables
        numeric vCounter
      endvariables
    
      ... do something ...
    
    end

**Related Information**  

[Proc: Data Types](DataTypes.md "Data types define the characteristics of the data and determine how Uniface handles the data during processing and storage. They are specified for parameters, variables, and return values in Proc, as well as for fields, global variables, and component variables.")

[Data Handling in Proc](Handling_data_in_Proc.md "The Proc language enables you to convert data from one type to another, perform arithmetic operations, extract data values, and perform string substitution. Uniface carries out implicit type conversion whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types. The Proc language also provides a number of functions that allow you to convert from one data type to another.")

[Storage Formats](Storage_formats.md "Although DBMS manufacturers use the term data type to describe the way data is handled and stored on disk, this invariably means the way the data is actually stored. For this reason, the term storage format is used for DBMS data types in Uniface documentation. A Uniface data type is defined in the model; a DBMS storage format is internal to the DBMS.")

Packing Codes

[Structs](structs.md "A Struct is a tree-like data structure in memory that is used to dynamically manipulate complex data and transform it from or to XML or Uniface component data. Variables of type struct are used to access the Struct. Proc commands, access operators, and information functions enable you create, build, and manipulate the Struct.")

[Handles](Handles2.md "A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.")