[📋 Table of Contents](../toc.md)

---

# ENDELEMENT

Operation activated by the SAX parser when it encounters an end tag.

Use the following syntax if namespace has already been enabled, or if namespace support is not required:

operation ENDELEMENT 

params 

   string Name: in 

endparams 

Implement your code here

end; ENDELEMENT operation

Use the following syntax to enable namespace support:

operation ENDELEMENT 

params 

   string Name: in 

   string QName: in 

   string URI: in 

endparams 

Implement your code here

end; ENDELEMENT operation

## Arguments

Table 1. Compatiblity Mode ParametersParameter | Description  
---|---  
Name | Name of the tag.  
  
Table 2. Namespace ParametersParameter | Description  
---|---  
Name | Unqualified tag name, which is the tag name without the prefix.  
QName | Fully-qualified tag name (that is, the tag name including the prefix)  
URI | Namespace with which prefix was previously associated, either in the same tag or in an earlier tag for which the end tag has not yet been parsed.  
  
## Description

This operation is called by PARSE and PARSEFILE for each end tag encountered. 

The values of the parameters are the same values that were provided with the corresponding STARTELEMENT invocation for the corresponding start tag.

**Related Information**  

STARTELEMENT