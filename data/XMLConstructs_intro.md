[📋 Table of Contents](../toc.md)

---

# XML Constructs

Uniface enables you to use and manipulate data in a variety of ways, including Structs, Uniface XML streams, and component-based APIs, UXMLREADER and UXMLWRITER .

The following topics describe the common XML constructs and how they may be handled in Uniface. 

**Subtopics**

  * XML Declaration  
An XML document may have a an XML declaration on the first line.
  * XML DOCTYPE Declaration  
The DOCTYPE, or Document Type Declaration can contain a reference to a DTD document, and it may contain locally defined declarations. 
  * XML Namespace Declaration  
A namespace declaration is an attribute with a fixed name xmlns, and which can occur multiple times in one start tag.
  * XML Element  
An XML element contains a start tag, content, and end tag. 
  * [XML Attribute](xmlAttribute.md)  
An XML attribute is an identifier associated with an XML tag. It has a unique name in the context of the tag, and a string value. A tag can have any number of attributes, including none.
  * [XML Comment](xmlComment.md)  
XML comments are embedded within <!-- --> tags.
  * XML Processing Instruction  
Processing instructions embed an application name and an instruction within <? ?> tags.

**Related Information**  

[Structs for XML Data](structsForXml.md "You can use the Proc instructions xmlToStruct and structToXml to convert complex data from and to XML.")

XML Streams

[APIs for XML Handling](xmlComponentApis.md "You can implement your own XML handlers using the APIs provided by the UXMLREADER and UXMLWRITER components, and SAX callback operations.")