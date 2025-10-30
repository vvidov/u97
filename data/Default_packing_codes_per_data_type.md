[📋 Table of Contents](../toc.md)

---

# Default Packing Codes Per Data Type

If no packing code or field interface definition is defined in the model, Uniface chooses a default based on the chosen data type. After that, the DBMS connector derives the optimum storage format for that combination of data type and packing code. 

The table shows the default packing codes that Uniface presents to the DBMS connectors when no packing code is specified. This does not mean that the defaults are passed on unchanged by the DBMS connectors, as each DBMS may require or prefer a different storage format. These defaults are therefore the model preferences. 

In many circumstances, the default packing codes can have confusing effects for the developer during compilation or when drawing forms, because they can cause unsuitable display formats to be adopted. It is very important to define a suitable interface definition.

Table 1. Default Packing Code and Layout per Data Type Uniface data type  |  Code  |  Default Packing Code  |  Default Layout  
---|---|---|---  
Boolean  |  B |  B  |  T|F  
Date  |  D |  D  |  DIS(ddmmyyyy)   
Datetime  |  E |  E  |  DIS(dd-MMM-yyyy hhnnss)   
Float  |  F |  F  |   
Image 1 |  I |  R  |   
Linear Date  |  LD |  D  |  DIS(ddmmyyyy)   
Linear Datetime  |  LE |  E  |  DIS(dd-MMM-yyyy hhnnss)   
Linear Time  |  LT |  T  |  DIS(hh:nn:ss)   
Numeric  |  N |  F  |   
Raw  |  R |  R  |   
String  |  S |  C40  |   
Time  |  T |  T  |  DIS(hh:nn:ss)   

**Related Information**  

Storage Formats

Format Conversions Between Uniface and DBMS Connector

____________________

1|  Only for images and glyphs  
---|---