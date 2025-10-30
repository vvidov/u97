[📋 Table of Contents](../toc.md)

---

# STARTPREFIXMAPPING

Operation activated by the SAX parser when it encounters a start tag with one or more xmlns (namespace) specifications.

operation STARTPREFIXMAPPING 

params 

   string Prefix: in 

   string URI: in 

endparams 

Implement your code here

end; STARTPREFIXMAPPING

## Parameters

Parameter | Description  
---|---  
Prefix | Namespace identifier  
URI | Namespace identified by the prefix.   
  
## Description

When this operation is defined, it is called by [PARSE](PARSE.md "Parses a specified XML stream.") and [PARSEFILE](PARSEFILE.md "Parses an XML document in the specified file.") when xmlns is encountered inside a start tag.

For example, given the following start tag: 

    <a:y xmlns="
         xmlns:a="
         xmlns:b="

STARTPREFIXMAPPING is invoked three times, with the following values:

Table 1. Invocation Parameter ValuesFor XML | Value of Prefix | Value of URI | Comments  
---|---|---|---  
xmlns=" | "" | " |  An xmlns specification that is not followed by a colon and a prefix name sets a default namespace (that is, the URI) for all tags up to the closing end tag. Any tag, up to the closing end tag, that doesnt have a prefix is considered to belong to the namespace indicated by this URI.   
xmlns:a=" | "a" | " | Any tag, up to the closing end tag, that starts with a: is considered to belong to the namespace indicated by this URI (").   
xmlns:a=" | "b" | " | Any tag, up to the closing end tag, that starts with b: is considered to belong to the namespace indicated by this URI (").   

**Related Information**  

[ENDPREFIXMAPPING](ENDPREFIXMAPPING.md "Operation activated by the SAX parser for each namespace specification in a start tag, when the parser encounters the corresponding end tag.")