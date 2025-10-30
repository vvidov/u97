[📋 Table of Contents](../toc.md)

---

# APIs for XML Handling

You can implement your own XML handlers using the APIs provided by the UXMLREADER and UXMLWRITER components, and SAX callback operations.

**Subtopics**

  * [Generating Customized XML](generatingXMLDocuments.md)  
To generate XML data, you can use the operations available from the UXMLWRITER component API. 
  * [Creating a SAX Event Handler](creatingSAXEventHandler.md)  
Before starting to parse XML documents using the UXMLREADER component, you need to implement the operations that handle parser events, such as starting and ending the document and elements, and error handling. 
  * [Reading and Parsing Customized XML](parsingXMLDocuments.md)  
You can parse XML documents stored in files, fields, or variables using the UXMLREADER component API.

**Related Information**  

[UXMLREADER](UXMLREADER.md "UXMLREADER is an internal Uniface component that enables you to parse XML documents stored in files, fields, or variables.")

[UXMLWRITER](UXMLWRITER.md "UXMLWRITER is an internal Uniface component that enables you to generate XML documents rather than having to code each character in the XML stream yourself.")

[SAX Callback Operations](SAXCallbackOperations.md "SAX callback operations are APIs that can be implemented on a user-defined SAX event handler. They enable you to use the parser information to manipulate and analyze XML data, and handle any errors that may be encountered.")