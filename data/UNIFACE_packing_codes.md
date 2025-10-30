[📋 Table of Contents](../toc.md)

---

# Packing Codes

Packing codes are mappings between Uniface data types and DBMS data types (storage formats). When writing a field, Uniface passes the data and a valid packing code to the DBMS connector, which uses the packing code to determine the appropriate storage format for storing the data in the target DBMS. Packing codes also determine how data is interfaced with 3GL routines 

**Subtopics**

  * [Default Packing Codes Per Data Type](Default_packing_codes_per_data_type.md)  
If no packing code or field interface definition is defined in the model, Uniface chooses a default based on the chosen data type. After that, the DBMS connector derives the optimum storage format for that combination of data type and packing code. 
  * [Overriding DBMS Connector Choice of Packing Code](Overriding_DBMS_driver_choice_of_packing_code.md)  
It might be necessary to force a particular packing code because, for example, you are using 3GL routines which require or supply data (or both), in a format not considered optimal by the Uniface DBMS connector. To force a packing code, precede the packing code definition with the equals sign (=).
  * [Packing Codes for Boolean Data](Packing_codes_for_Boolean_data1.md)  
The default packing code for Boolean data is B, but there are a number of other available.
  * [Packing Codes for Numeric Data](Packing_codes_for_numeric_data1.md)  
The Uniface Numeric and Float data types are associated with many packing codes.
  * [Packing Codes for Date and Time Data](Packing_codes_for_date_and_time_data1.md)  
Uniface has Date, Time, and Datetime data types (and linear variations of these) are associated with a variety of packing codes. 
  * [Packing Codes for Other Data](Packing_codes_for_other_data1.md)  
String, Image, and Raw data can be mapped to a variety of packing codes, including W for Unicode characters.

**Related Information**  

[Storage Formats](Storage_formats.md "Although DBMS manufacturers use the term data type to describe the way data is handled and stored on disk, this invariably means the way the data is actually stored. For this reason, the term storage format is used for DBMS data types in Uniface documentation. A Uniface data type is defined in the model; a DBMS storage format is internal to the DBMS.")