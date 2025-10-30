[📋 Table of Contents](../toc.md)

---

# Storage Formats

Although DBMS manufacturers use the term data type to describe the way data is handled and stored on disk, this invariably means the way the data is actually stored. For this reason, the term _storage format_ is used for DBMS data types in Uniface documentation. A Uniface data type is defined in the model; a DBMS storage format is internal to the DBMS. 

For example, the Sybase Datetime data type is referred to as the Sybase Datetime storage format. 

Uniface matches the Uniface data type to the DBMS storage format using a _packing code_ , which is specified in the field interface definition. In most cases, a field interface definition consists of only a packing code (and optional field length), but it can also contain rules for subfields and variable-length techniques. 

The DBMS connector maps the field interface definition to the most appropriate DBMS storage format. By determining the optimum storage format in the DBMS connector rather than in the model, applications can remain independent of the underlying DBMS. 

## Type of DBMS 

Mapping a Uniface data type and packing code to a storage format depends on the DBMS, and whether it is a field-level or record-level database:

  * Field-level DBMSs generally have their own packing codes for Boolean, Numeric, Float, Date, Time, and DateTime. The Uniface logical packing codes you specify will be considered when storing data, but only if they do not conflict with those prescribed by the underlying DBMS. 

  * Record-level DBMSs, by their nature not concerned with fields, do not have packing codes, but usually reserve sufficient room in the record to accommodate storage of the data using your specified data types and packing codes.

## From Model Definitions To Storage Formats

The Uniface data type and the packing code defined in the application model are used at runtime to determine the storage format and layout, as shown in the following table: 

Table 1. Conversion Process From Application Model to Storage Format  Application Model | Runtime  
---|---  
Definition | Property |   
Entity |  DBMS Path |  Uniface uses this information to identify the DBMS connector to use and to obtain logon information from the assignment file.  In an assignment file, this path can be assigned to another path (for example, $ORA=$RMS or $DEF=$SYB).   
Field | Data Type |  Uniface knows what kind of data to expect in this field and how to perform data validation.   
| Interfacea packing code is entered for the data in a field in the field interface definition. If no packing code is specified, Uniface supplies a default based on the data type.  |  Uniface knows how to store the data in the DBMS, and what the preferred storage layout in the DBMS is.   
  
**Subtopics**

  * Format Conversions Between Uniface and DBMS Connector  
To ensure that every Uniface packing code can be used with every supported DBMS, even if the underlying DBMS does not support that packing code, Uniface uses information from the individual database connectors. When first activated, a database connector presents to Uniface a full table of packing code mappings in which every packing code not supported by the DBMS is remapped to an alternative format. 

**Related Information**  

Packing Codes