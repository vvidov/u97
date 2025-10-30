[📋 Table of Contents](../toc.md)

---

# UXMLREADER 

UXMLREADER is an internal Uniface component that enables you to parse XML documents stored in files, fields, or variables.

The UXMLREADER acts as an intermediary between the SAX parser and a SAX event handler. To use the UXMLREADER you need to implement a component that handles SAX callback operations.

## Operations

For descriptions of the available operations, see the sub-topics.

**Subtopics**

  * [PARSE](PARSE.md)  
Parses a specified XML stream. 
  * [PARSEFILE](PARSEFILE.md)  
Parses an XML document in the specified file.
  * [SETHANDLER](SETHANDLER.md)  
Specifies the component instance to serve as the SAX handler. 

**Related Information**  

[Creating a SAX Event Handler](creatingSAXEventHandler.md "Before starting to parse XML documents using the UXMLREADER component, you need to implement the operations that handle parser events, such as starting and ending the document and elements, and error handling.")

[Reading and Parsing Customized XML](parsingXMLDocuments.md "You can parse XML documents stored in files, fields, or variables using the UXMLREADER component API.")

[SAX Callback Operations](SAXCallbackOperations.md "SAX callback operations are APIs that can be implemented on a user-defined SAX event handler. They enable you to use the parser information to manipulate and analyze XML data, and handle any errors that may be encountered.")