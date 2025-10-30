[📋 Table of Contents](../toc.md)

---

# Packing Code to DBMS Storage Format Mappings

Uniface automatically maps model-level packing codes to connector-level packing codes, so the connector only needs to be aware of the connector-level packing codes.

The purpose of this mapping is twofold: 

  * It enables the connector to restrict the number of packing codes that it supports, without restricting the portability of Uniface applications. Remember that the designer has a choice of a few hundred combinations of Uniface data type and packing code for every field definition. 

  * It reduces the complexity of the connector by mapping application model packing codes to preferred connector-level packing codes. The connector does not generally need to perform data conversions, since it only supports the packing codes that correspond directly to a DBMS storage format. Uniface handles the conversion for you. 

There is a distinction between original connector-level packing codes and redefined connector-level packing codes. The connector must specify a mapping table in uinfo->upfmt[] in the Info connector request. This table specifies the mapping from original connector- level packing codes to redefined connector-level packing codes. 

Every DBMS connector is responsible for mapping the redefined connector-level packing codes to storage formats recognized by the API of the DBMS. The following illustration shows the complete mapping process: 

![Graphical content.](../images/PackingCodeMappingProcess2.jpg)

For the application designer, the illustrated process is invisible. In the rest of the Uniface documentation, there is no distinction made between the application model-level packing codes and the connector-level packing codes. 

## More Information

  * For packing code mappings of the DBMS connectors Uniface provides, see the appropriate connector documentation in [Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages."). 

  * For connector-level packing codes, see [Connector-Level Packing Codes](Connector_level_packing_codes.md "The symbolic values for the connector level packing codes are defined in the unidbm.h include file provided by Uniface."). 

  * For possible redefinitions of connector-level packing codes, see the uinfo->upfmt field in uinfo.