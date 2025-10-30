[📋 Table of Contents](../toc.md)

---

#  XML Facilities

The Extended Markup Language (XML) provides a standardized format for exchanging information. Uniface uses XML to import and export Repository data as well-formed XML, and to communicate between components using XML streams. It also provides a variety of ways to read, write, parse, and manipulate XML so that you can convert and transform it into other formats and data structures. 

Uniface provides functionality exporting and importing repository data as XML, for generating and defining DTDs, writing and reading XML streams and files, validating and parsing XML, transforming XML using XSLT, and for reconnecting disconnected record sets (for example, in web applications). 

Uniface supports two approaches to inter-component communication:

  * Declarative XML handling is a simple way to write and read XML streams using Uniface-compliant DTDs. Uniface provides built-in parsing to write, read, and validate XML streams. The structure of the XML streams is determined by Uniface and any XML it reads must comply to that structure.

  * Procedural XML handling provides complete flexibility, so the XML data does not need to conform to Uniface's own DTD. Instead, you can transform any XML into a format that is appropriate for your purposes. For example, you can generate or read XML data required by non-Uniface sources such as web services. 

You can mix and match approaches as required. For example, you can convert an XML document to a Struct, and manipulate it to create another Struct that can be loaded into a component data structure. Or you can transform it into Uniface-compliant XML that is loaded into a component. 

**Subtopics**

  * [Declarative XML Handling](DeclarativeXMLHandling.md)  
Declarative XML handling is a simple way to write and read XML streams using Uniface-compliant DTDs, element-to-field mappings, and the xmlsave and xmlload Proc statements. 
  * [Procedural XML Handling](ProceduralXMLHandling.md)  
Handling XML procedurally is much more flexible than Uniface's default approach. It enables you to write, read, and parse _any_ XML data in streams and files. You can manipulate XML using Structs, or you can implement your own XML handler using the APIs provided by Uniface.
  * XML Streams  
XML data streams enable loosely coupled connections between components, and provide a standardized format for data transport between components. Uniface can transfer field data and data relationships via XML stream parameters. It can also attach processing information to data in an XML stream to allow the data state to be transported with the data.
  * XSLT  
The Extensible Stylesheet Language for Transformations (XSLT) is an XML-based language for expressing transformations to the structure of XML streams. Given a well-formed XML stream as input, XSLT can be used to construct an output in XML or other character-based output formats. 

**Related Information**  

[Transforming Complex Data Using Structs](HandlingComplexDynamicData.md "You can dynamically transform complex data structures, such as XML, JSON, or Uniface component structures, into another format using in-memory data structures called Structs.")

XML Constructs