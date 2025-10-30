[📋 Table of Contents](../toc.md)

---

# Declarative XML Handling

Declarative XML handling is a simple way to write and read XML streams using Uniface-compliant DTDs, element-to-field mappings, and the xmlsave and xmlload Proc statements. 

Uniface provides the following facilities for declarative XML handling:

  * xmlstream data type for fields and operation parameters. 

  * Default mapping between Uniface data structures and XMLentities and fields are expressed as elements in XML. 

  * DTD Editor that can be used to view and define DTDs used by XML streams. It can also be used to generate Uniface-compliant DTDs for declarative XML handling. 

  * Proc statements for writing, reading, and validating Uniface-compliant XML streamsuse xmlsave, xmlload, and xmlvalidate. 

  * Proc statements reconnect and retrieve/reconnect to reconnect an XML stream containing disconnected record sets with their data source.

## Uniface-Compliant XML Streams

For declarative XML handling, XML streams must comply to the Uniface XML structure, in which Uniface entities and fields are represented as XML elements and modification and validation status as XML attributes. Fields are represented as child elements of the entitys element. Inner entities are represented as child elements of the outer entity. The structure of the XML stream (including the names, nesting, and order of all elements) is declared by a DTD, which is defined in the application model. DTDs can be generated from application model entities or from components.

Uniface can include processing information in the XML stream as XML attributes. These describe the modification and validation status of the occurrences, and enable the data to be reconnected to its source. 

For more information, see XML Streams and XML Constructs.

## Proc

The xmlsave Proc statement saves the data from fields (and their modification and validation state) on a component into an XML stream, converting it to comply with the XML 1.0 standard. The XML stream is stored in a variable or parameter with xmlstream data type. 

The xmlload extracts data from an XML stream and places the data as in the component. Using a DTD and an element-to-field map, it converts element values into Uniface field values. 

When converting dat between Uniface and XML, these Proc statements also automatically convert data types and substitute characters reserved for XML syntax, as required.

To validate Uniface-compliant XML streams, you can use the xmlvalidate Proc statement.

**Subtopics**

  * Uniface XML Stream Processing  
Uniface uses the xmlsave and xmlload Proc statements to transfer and convert data (including validation and modification state) between Uniface component and XML streams. Attributes determine the state of data in an XML stream. These are defined in the DTD for the XML stream. 
  * [Saving and Loading XML Streams](Create_and_send_an_XML_stream.md)  
You can exchange data between components using XML streams, and reconnect disconnected record sets held in XML streams. The structure of an XML stream is defined by the rules specified in a DTD. The XML stream parameter type allows you to send disconnected record sets between components.
  * Handling XML Fragments  
XML fragments are pieces of XML-encoded data in the content of elements mapped to Uniface fields. xmlsave and xmlload cannot handle them properly unless the DTD for fields containing XML mark-up is modifed to allow a _partial copy_ of the data. This allows the data to be passed directly between the component and the XML stream, without parsing or additional translation or substitution by Uniface. 
  * Remotely Validating XML Streams  
You can use XML streams to pass data to another component for validation. This process is known as remote validation. The benefit of remote validation is that validation logic can be centralized and located in dedicated validation components.

**Related Information**  

XML Constructs