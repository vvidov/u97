[📋 Table of Contents](../toc.md)

---

# XML Element Declaration

An element declaration defines the name and content model of an XML element. 

The XML standard's syntax for element declarations is as follows:

<!ELEMENT ElementName (Content )>

ContentList has the following format: 

{(}ElementName1MultiplicityOperator _connector_ ElementName 2 MultiplicityOperator... Connector ElementName n MultiplicityOperator{)MultiplicityOperator} 

## Meaning

  * ElementNamename of the element 

  * Content content allowed for that element. This can be one of the following: 

    * EMPTYno content. 

    * ANYno restrictions on the content. 

    * PCDATAparsed character data (string data). 

    * ContentListlist of child elements and PCDATA sections that the element can contain. 

  * MultiplicityOperatorsingle character that defines how many times an element can occur in the stream. The available options are: 

    * ?the element can occur zero or one times in the stream. 

    * *the element can occur zero, once or many times in the stream. 

    * +the element can occur once or many times in the stream. 

    * No operatorthe element must occur exactly once in the stream. 

  * Connectorcomma (,) or a pipe (|). 

## Uniface XML Streams

For information on element declarations for Uniface-compliant XML streams, see [Uniface-Compliant Element Declarations](Element_declarations.md "Uniface supports a subset of the element declarations available in the XML standard, namely declarations for root elements, and elements representing entities and fields.").

## XML Structs

In an XML-based Struct, an element declaration is represented as a named Struct Named Struct with element name, and one nameless scalar member with the value. The xmlClass tag is element-declaration.

**Related Information**  

[Structs for XML Data](structsForXml.md "You can use the Proc instructions xmlToStruct and structToXml to convert complex data from and to XML.")

[Struct Annotations for XML](xmlAnnotations.md "When converting between XML and Structs using xmlToStruct or structToXml, you can set and retrieve annotations that provide information that guides the conversion \(or reverse conversion\).")

[Uniface-Compliant Element Declarations](Element_declarations.md "Uniface supports a subset of the element declarations available in the XML standard, namely declarations for root elements, and elements representing entities and fields.")

XML Streams