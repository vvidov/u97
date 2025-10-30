[📋 Table of Contents](../toc.md)

---

# Data Type

Uniface data type to use for this field or variable

Attribute | Value  
---|---  
Physical Property Name| U_DTYP  
Property Type| choice  
Value | Representation  
---|---  
S| String  
R| Raw data  
N| Numeric  
F| Floating decimal point  
D| Date  
T| Time  
E| Combined date and time  
B| Boolean  
I| Image (any source)  
I#| Image (database)  
I@| Image (disk file)  
I^| Image (glyph)  
I&| Image (URL)  
LD| Linear date  
LT| Linear time  
LE| Linear date and time  
H| Handle  
HP| Public handle  
HA| Partner handle  
XM| XMLStream  
  
## Description

The default value of a field is determined by the installed set of default objects. You can change the installed set if required, thereby changing the default values used. In most cases, the default data type is string.

## Data Type Any for Component Variables

For component variables, it is also possible to select $ (Any) in the Data Type field. This indicates that the data type is determined by the source data that you assign to the variable. You cannot use a Display Format with the Any data type. 

**Related Information**  

[Proc: Data Types](DataTypes.md "Data types define the characteristics of the data and determine how Uniface handles the data during processing and storage. They are specified for parameters, variables, and return values in Proc, as well as for fields, global variables, and component variables.")