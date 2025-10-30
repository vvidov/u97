[📋 Table of Contents](../toc.md)

---

# Field Interfaces

A field interface defines the physical storage format of the field in the database. Field interface definitions can consist of simple requests to use DBMS defaults, or they may be complex definitions for variable-length techniques, subfields, and so on. 

Field interface definitions determine characteristics such as the:

  * Uniface data type of the field 

  * Packing code used when the field is stored 

  * Fixed length of the field 

They can also include rules about handling subfields and variable length fields.

You can define field interfaces directly for individual fields or create a field interface template that can be used by multiple fields. 

**Related Information**  

[Field Interface Definitions](fieldInterfaceDefinitions.md "In field interface definitions, you can specify the data types, packing codes, variable-length techniques, and shorthand codes.")

Field Interface Shorthand

[Data Types](Data_types.md "Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage.")

Storage Formats

Packing Codes

Templates