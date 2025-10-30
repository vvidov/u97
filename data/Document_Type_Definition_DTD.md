[📋 Table of Contents](../toc.md)

---

# Uniface DTDs

A Document Type Definition (DTD) defines rules for the structure of an XML stream. In Uniface, a DTD is a development object that includes DTD definitions and a default mapping between the elements defined by the DTD and component fields and entities. 

A DTD specifies the elements allowed in an XML document, including their multiplicity, attributes, order, and content. An element can be set to occur once only, zero or once, any number of times, or one or more times. It can contain data, other elements, or a combination of data and elements. Elements can be constrained to occur in a specific sequence, or they can be allowed to occur in any order. DTDs are specified in the XML standard, issued by the  World Wide Web Consortium. 

## Uniface-Compliant DTDs

However, XML DTDs allow data structures that do not correlate to relational database or Uniface data structures. When handling XML declaratively, DTDs must meet the the following criteria: 

  * Elements that represent entities: 

    * _must_ contain elements only 

    * _can_ be set to occur exactly once, 0-n times, 1-n times, or 0-1 times within each instance of their parent element 

  * Elements that represent fields: 

    * _must_ have PCDATA as their content model 

    * _must_ be a child of an element representing the fields entity 

    * _must_ occur once within each instance of the parent element 

  * Always _avoid_ mixed content (this means that you must never allow an element to contain PCDATA and elements) 

## Storing and Compiling DTDs

DTDs are stored in the UCDTYP.DICT table. Compiling DTD objects places the DTDs in resource files (\dtd\Entity@Model.dtd ) or in UULANA. 

![Note icon](../images/note_icon.gif)Note: Although compiled DTDs have a .dtd extension, they are not normal text DTD files. 

If a DTD specifies a file name in its properties, compiling the DTD also creates a text file with a .dtd file extension. These files conform to the XML standard for DTDs. The default mapping between XML elements defined by the DTD and Uniface fields is compiled in the ULANA table, and is not stored in the DTD text file. 

Use the /urr command line switch to copy the DTD declarations, default mapping, and other properties from the ULANA table to the URR file. 

**Subtopics**

  * Uniface-Compliant Element Declarations  
Uniface supports a subset of the element declarations available in the XML standard, namely declarations for root elements, and elements representing entities and fields. 
  * [Uniface-Compliant Attribute Declarations](Attribute_declarations.md)  
Uniface supports a subset of the attribute declarations that are available in the XML standard, namely declarations for attributes for processing information, and declarations for namespaces. 
  * Null Values and Included Uniface Entities in XML  
Null fields are saved into XML streams as empty elements. This means that a null field is indistinguishable from an empty string. When an empty element is loaded into a numeric field it is converted into a zero numeric value.
  * DTD and XML Restrictions  
DTDs allow data structures that do not correlate to relational database or Uniface data structures. Uniface provides no or limited support for such structures in DTDs and XML streams that are handled with xmlload and xmlsave.
  * Examples of DTDs and XML Streams  

**Related Information**  

DTD and XML Restrictions