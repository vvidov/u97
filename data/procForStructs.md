[📋 Table of Contents](../toc.md)

---

# Proc for Manipulating Structs

The Proc language provides a struct data type, Proc statements and functions, as well as access operators and Struct functions that enable you to manipulate data in a Struct and transform it into other data formats.

Table 1. Proc for Creating and Transforming Structs  Proc |  Description   
---|---  
[struct](DataTypeStruct.md "Uniface data type containing an ordered collection of references to one or more Struct nodes.") |  Data type for variables and parameters  
[$newstruct](newstruct.md "Explicitly create a new Struct with no members") |  Create a new, empty Struct   
[$equalStructRefs](equalStructRefs.md "Checks whether two variables of type struct reference the same physical Struct.") |  Checks whether struct variables point to the same Struct.  
[componentToStruct](componentToStruct.md "Place component data in a Struct.") |  Convert Uniface component data into a Struct   
structToComponent |  Load data from a Struct into a Uniface component   
xmlToStruct |  Convert XML data into a Struct  
structToXml |  Convert Struct data into XML   
[jsonToStruct](jsonToStruct.md "Convert a JSON text to a Struct.") |  Convert JSON data into a Struct  
structToJson |  Convert a Struct into JSON  
  
To query Structs and their members, get or set Struct annotations, or insert, move, and delete Struct members you can use the Struct functions. Both members and functions can be addressed using the de-reference access operator. For more information, see Struct Functions and Struct Access Operators.

**Related Information**  

Struct Access Operators

Struct Functions