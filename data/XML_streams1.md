[📋 Table of Contents](../toc.md)

---

# XML Streams

XML data streams enable loosely coupled connections between components, and provide a standardized format for data transport between components. Uniface can transfer field data and data relationships via XML stream parameters. It can also attach processing information to data in an XML stream to allow the data state to be transported with the data.

## Uniface-Compliant XML Streams

For data in Uniface components, you can choose to handle XML streams declaratively. In this case, the structure of the XML stream is determined by Uniface using DTDs that are generated from application model entities or components and Uniface field-to-XML element mappings. 

Uniface entities and fields are represented as XML elements and modification and validation status as XML attributes. Fields are represented as child elements of the entitys element. Inner entities are represented as child elements of the outer entity. The structure of the XML stream (including the names, nesting, and order of all elements) is declared by a DTD, which is defined in the application model. Uniface uses attributes in XML streams to store data processing information and to define custom attributes.

Only fields of the type database or non-database are allowed in XML streams. The value of a boilerplate or control field cannot be included in an XML stream when using xmlsave or xmlload. XML streams do not make a distinction between database and non-database fields, nor between fields and entities defined in a component or in an application model. Data is saved into and loaded from XML streams in the same way, regardless of whether the entity or field occurs in your application model. 

The data stream is processed to comply with the XML 1.0 standard. 

Uniface converts data in fields to XML element values. This can require some conversion of data types, and substitution of characters reserved for XML syntax. These tasks are handled by the Proc xmlload, xmlsave, and reconnect and retrieve/reconnect statements. 

Use the Proc functions $occcrc, $occstatus, $occproperties and $fieldproperties to access processing information loaded from an XML stream. The statement retrieve/reconnect requires processing information in order to reconnect data to a database. 

## User-Defined XML Streams

If you handle XML procedurally, you have much more flexibility in the structure of the XML data and what you do with it. There are no limitations on the structure of the XML. 

**Subtopics**

  * [Attributes in Uniface XML Streams](Attributes_in_XML_streams.md)  
Uniface uses attributes in XML streams to store data processing information and to define custom attributes.
  * [Uniface DTDs](Document_Type_Definition_DTD.md)  
A Document Type Definition (DTD) defines rules for the structure of an XML stream. In Uniface, a DTD is a development object that includes DTD definitions and a default mapping between the elements defined by the DTD and component fields and entities. 
  * [Working with DTDs](workingWithDTDs.md)  

  * [Mapping Between Uniface and XML Streams](Default_DTD_mapping_and_mapping_defined_on_a_component.md)  
Uniface field and entity names can be mapped to elements in XML streams. This enables Uniface to transport values between XML streams and component fields. Default mappings can be defined for the application model and local mappings can be made for component data.

**Related Information**  

[Loosely Coupled Connections](Loosely_coupled_connections.md "Components are connected by the operations they expose to each other, and these connections can be loosely or tightly coupled. Components are loosely coupled if you can make changes to the internal structure of a component without having to make changes to the components with which it communicates. Components are tightly coupled if changes to one component require that changes also be made to related components.")

[Disconnected Record Sets](Disconnected_record_sets.md "Disconnected record sets provide a way for components to maintain and share data and its state \(such as whether the data has been modified\) even when a connection to a database is not available. They are typically used for communication between web components \(server pages and web services\) and are usually implemented as XML, JSON, or Uniface Structs.")

[Proc for Disconnected Record Sets](ProcforDisconnectedRecordSets.md "Uniface supports XML, JSON, and Uniface Structs for disconnected record sets and provides specialized Proc instructions for saving, loading, reconnecting and querying data from disconnected record sets.")