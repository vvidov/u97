[📋 Table of Contents](../toc.md)

---

# Data Storage

Field interface definitions determine how data is stored in a specific DBMS storage format, and how Uniface deals with the data when it is retrieved. The definitions specify the _Uniface data type_ and _packing codes_ , which are mapped by the DBMS connector to the DBMS data type, known as a _storage format_. 

You can specify field interface definitions when defining fields, field templates, field interface templates, and when perfroming global updates on fields. 

## Uniface Record Structure

Uniface imposes a maximum number of 256 fields per entity. The Uniface entity can be split into a fixed-length part and a variable-length part. The fixed-length part contains all fixed-length fields, the variable-length part contains all variable-length fields, if any are defined in the entity. This division is enforced because when you define an entity, all variable-length fields must be added to the end of the entity. A variable-length part is also created when the entity contains an included entity. The maximum size of the fixed-length part of a record is 32KB. 

As most DBMSs require fixed-length indexed fields, this requirement is enforced by Uniface. This means that all index and key fields must be defined in the fixed-length part of the entity. Uniface imposes a maximum size limit of 500 bytes for an index or primary key. 

You can define variable-length fields and included entities in the variable-length portion of a record by using the field and entity interface models. As far as most DBMSs are concerned, the variable portion is simply a single long field. If not supported by the underlying DBMS, Uniface maps variable-length fields and included entities into this field in the format defined in the application model. 

![Caution icon](../images/caution_icon.jpg)Caution:

Using special Uniface functionality for field and entity interface definitions can severely reduce the accessibility of your data by other programs if your DBMS does not support these techniques. 

**Subtopics**

  * [Data Types](Data_types.md)  
Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage. 
  * Storage Formats  
Although DBMS manufacturers use the term data type to describe the way data is handled and stored on disk, this invariably means the way the data is actually stored. For this reason, the term _storage format_ is used for DBMS data types in Uniface documentation. A Uniface data type is defined in the model; a DBMS storage format is internal to the DBMS. 
  * Packing Codes  
Packing codes are mappings between Uniface data types and DBMS data types (storage formats). When writing a field, Uniface passes the data and a valid packing code to the DBMS connector, which uses the packing code to determine the appropriate storage format for storing the data in the target DBMS. Packing codes also determine how data is interfaced with 3GL routines 

**Related Information**  

[Field Interface Definitions](fieldInterfaceDefinitions.md "In field interface definitions, you can specify the data types, packing codes, variable-length techniques, and shorthand codes.")

[Proc: Data Types](DataTypes.md "Data types define the characteristics of the data and determine how Uniface handles the data during processing and storage. They are specified for parameters, variables, and return values in Proc, as well as for fields, global variables, and component variables.")