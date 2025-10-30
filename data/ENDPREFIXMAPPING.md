[📋 Table of Contents](../toc.md)

---

# ENDPREFIXMAPPING

Operation activated by the SAX parser for each namespace specification in a start tag, when the parser encounters the corresponding end tag. 

operation ENDPREFIXMAPPING 

params 

   string Prefix: in 

endparams 

Implement your code here

end; ENDPREFIXMAPPING operation

## Parameters

Parameter | Description  
---|---  
Prefix | Namespace identifier  
  
## Description

When this operation is defined, it is called by PARSE and PARSEFILE when the end tag belonging to a start tag that has an xmlns attribute is encountered. It is called once for each xmlns specification in the start tag, in reverse order, and it is called before the STARTELEMENT operation.

For example, given the following XML code, 

    <a:y xmlns="
         xmlns:a="
         xmlns:b=" ...
    </a:y>

ENDPREFIXMAPPING is called for each xmlns specification, in the following order:

Table 1. Invocation Parameter ValuesFor XML | Value of Prefix | Comments  
---|---|---  
xmlns:a=" | "b" | Indicates the end of the scope of prefix b. Subsequent tags in the XML document cannot use this prefix, without redefining it using a xmlns:b= specification  
xmlns:a=" | "a" | Indicates the end of the scope of prefix a. Subsequent tags in the XML document cannot use this prefix, without redefining it using a xmlns:a= specification  
xmlns=" | "" | Indicates the end of the scope of the default namespace. Subsequent tags without a prefix will not belong to this default namespace.  
  
STARTELEMENT is called only after these calls to ENDPREFIXMAPPING.

**Related Information**  

STARTPREFIXMAPPING

STARTELEMENT