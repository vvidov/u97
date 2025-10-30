[📋 Table of Contents](../toc.md)

---

# SAX Callback Operations

SAX callback operations are APIs that can be implemented on a user-defined SAX event handler. They enable you to use the parser information to manipulate and analyze XML data, and handle any errors that may be encountered.

SAX stands for Simple API for XML. It is a standard for accessing information in XML documents using a programming language and a parser for that language. Originally for Java only, there are now versions for several programming language environments. 

XML namespaces are supported (on Windows, Unix, and iSeries), either by using the STARTPREFIXMAPPING or ENDPREFIXMAPPING operations in your SAX event handler, or by implementing the STARTELEMENT or ENDELEMENT operations with namepace-specific parameters.

## Operations

For descriptions of the available operations, see the sub-topics.

**Subtopics**

  * STARTDOCUMENT  
Operation activated by the SAX parser when the start of an XML document is encountered.
  * [ENDDOCUMENT](ENDDOCUMENT_1.md)  
Operation activated by the SAX parser when the end of an XML document is encountered.
  * STARTPREFIXMAPPING  
Operation activated by the SAX parser when it encounters a start tag with one or more xmlns (namespace) specifications.
  * [ENDPREFIXMAPPING](ENDPREFIXMAPPING.md)  
Operation activated by the SAX parser for each namespace specification in a start tag, when the parser encounters the corresponding end tag. 
  * STARTELEMENT  
Operation activated by the SAX parser when a start tag is encountered.
  * [ENDELEMENT](ENDELEMENT.md)  
Operation activated by the SAX parser when it encounters an end tag.
  * [CHARACTERS](CHARACTERS_1.md)  
Operation activated by the SAX parser when it encounters character data after the start of an element.
  * [COMMENT](COMMENT.md)  
Operation called by the SAX parser when it encounters a comment in the XML document. 
  * [ERROR](ERROR.md)  
Operation activated by the SAX parser when it issues a recoverable error.
  * [FATALERROR](FATALERROR.md)  
operation activated by the SAX parser when it issues a non-recoverable error.
  * [NOTATIONDECL](NOTATIONDECL.md)  
Operation activated by the SAX parser when it encounters a notation declaration in a DTD
  * [PROCESSINGINST](PROCESSINGINST.md)  
Operation activated by the SAX parser when a processing instruction is encountered.
  * [RESOLVEENTITY](RESOLVEENTITY.md)  
Operation activated by the SAX parser when it encounters external DTD declarations and unrecognized XML entity references. It must return the text or DTD to be substituted at the reference location.
  * UNPARSEDENTITY  
Operation activated by the SAX parser when it encounters entity declarations in a DTD that contain the NDATA keyword. 
  * WARNING  
Operation called by the SAX parser when it issues a warning.
  * WHITESPACE  
Operation activated by the SAX parser when it encounters character data that it considers to be ignorable whitespace.

**Related Information**  

[Creating a SAX Event Handler](creatingSAXEventHandler.md "Before starting to parse XML documents using the UXMLREADER component, you need to implement the operations that handle parser events, such as starting and ending the document and elements, and error handling.")