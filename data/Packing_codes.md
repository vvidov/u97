[📋 Table of Contents](../toc.md)

---

# Uniface Packing Codes

Packing codes are mappings between Uniface data types and DBMS storage formats. When writing a field, Uniface passes the data and a valid packing code to the DBMS connector, which uses the packing code to determine the appropriate storage format for storing the data in the target DBMS. Packing codes also determine how data is interfaced with 3GL routines. 

Uniface packing codes allow the designer to influence the mapping from Uniface data types to DBMS storage formats. They ensure that Uniface can guarantee the portability of Uniface applications. 

Packing codes can be defined, or redefined, on the model level and on the connector level (also called the internal level). Uniface automatically maps model-level packing codes to connector-level packing codes, so the connector only needs to be aware of the connector-level packing codes. 

When developing a DBMS connector, you must provide mappings from the connector-level packing codes to the DBMS storage formats. 

If the DBMS supports a storage format that is not covered by a Uniface connector-level packing code, this can be solved either by recognizing this limitation and never using that DBMS storage format, or by carrying out the required data conversion in the connector itself. The solution depends on the extent of the incompatibility. 

If Uniface supports a connector-level packing code that does not have a corresponding storage format in your DBMS, you can resolve this by mapping the packing code to one of the ASCII String packing codes, or by converting the data in the connector to map the packing code to an alternative storage format. 

**Subtopics**

  * [Packing Code to DBMS Storage Format Mappings](Mapping_UNIFACE_packing_codes.md)  
Uniface automatically maps model-level packing codes to connector-level packing codes, so the connector only needs to be aware of the connector-level packing codes.
  * Unsupported DBMS Storage Formats  
It is possible that your DBMS supports a storage format that is not covered by a Uniface connector-level packing code.
  * Unsupported Uniface Packing Codes  
It is possible that Uniface supports a connector-level packing code that does not have a corresponding storage format in your DBMS. 
  * [Implementing Packing Codes](Implementing_packing_codes.md)  
It is important to map connector-level packing codes to the appropriate storage format whenever possible. The Uniface data type associated with the packing code must correspond to the data type associated with the DBMS storage format. 
  * [Connector-Level Packing Codes](Connector_level_packing_codes.md)  
The symbolic values for the connector level packing codes are defined in the unidbm.h include file provided by Uniface. 

**Related Information**  

Data Storage