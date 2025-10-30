[📋 Table of Contents](../toc.md)

---

#  ADDPREFIXMAPPING

Adds a namespace to the beginning of an element tag.

ADDPREFIXMAPPING (Prefix, URI)

## Parameters

Parameter |  Data Type |  Direction |  Description  
---|---|---|---  
Prefix |  String |  IN |  Namespace identifier prefixed to element name; maximum length is 40 bytes.  
URI |  String |  IN |  URL or other URI for the namespace; maximum length is 512 bytes.  
  
## Description

Call the ADDPREFIXMAPPING operation after calling the STARTELEMENT operation or another ADDPREFIXMAPPING operation.

The prefix defined with it does not have to be the same one used in the STARTELEMENT invocation. Thus, if the STARTELEMENT itself added a namespace specification, then ADDPREFIXMAPPING will add a second (or third or fourth ) to the tag. 

     variables
       handle  writer
    endvariables
    
    newinstance "UXMLWRITER", writer
    writer->startdocument(...)
    ...
    writer->startelement("p", "tag", ") ; result:  <p:tag xmlns:p="
    
    writer->addprefixmapping("s", ")            ; result:  <p:tag xmlns:p=" xmlns:s="
    writer->addprefixmapping("", ")       ; result:  <p:tag xmlns:p=" xmlns:s=" xmlns="
    ...

**Related Information**  

STARTELEMENT