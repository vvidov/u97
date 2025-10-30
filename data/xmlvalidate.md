[📋 Table of Contents](../toc.md)

---

# xmlvalidate

Validate an XML stream. 

xmlvalidate{/file} XMLStream{, ValidationData}

## Switches

/fileinstructs xmlvalidate to treat ValidationData as a system path to a DTD file. 

## Parameters

  * XMLStreamfield, variable, or parameter containing the XML stream. 

  * ValidationDatafield, variable, or parameter containing the validation rules to be applied to XMLStream; can refer to a Repository object, to a file, or can contain the validation rules itself. 

## Return Values

Table 1. Values commonly returned by $procerror following xmlvalidate  Value  |  Error constant  |  Meaning   
---|---|---  
-1  |  <UGENERR_ERROR> |  An error occurred   
-1406  |  <UPROCERR_MEMORY> |  Memory allocation failure   
-1504  |  <UXMLERR_VALIDATE> |  An error occurred during validation of an XML stream   
  
Additional information is provided in $procerrorcontext, such as error messages from the XML parser. 

## Use

Allowed in all Uniface component types.

## Description

xmlvalidate validates an XML stream. 

Validation objects (files, variables and so on) must follow the W3C Recommendations for DTDs. Furthermore, DTD objects should not contain the following items: 

  * XML declaration (for example, <?xml version="1.0"?>) 

  * Enclosing DOCTYPE declaration (in fact, DTDs that include a DOCTYPE declaration do not conform to the XML 1.0 Recommendation.) 

If ValidationData is omitted, Uniface reads the DTD declarations embedded in the XMLStream. If no declarations are embedded in XMLStream, the parser reports a validation error. 

If XMLStream contains embedded element and attribute declarations and you also specify ValidationData, the XML parser receives multiple declarations for items in the stream. The XML parser reports a validation error in this situation. 

xmlvalidate applies the following rules to distinguish ValidationData: 

  * If the argument /file is used, ValidationData is treated as a system path . 

  * If ValidationData uses DTD syntax, xmlvalidate treats ValidationData as a DTD. 

  * Otherwise, ValidationData is treated as the name of a DTD stored in the Repository. 

When ValidationData specifies a DTD stored in the Repository, use the following format: 

{DTD:}Name.Model

  * DTD:specifies that the XML stream is defined using a DTD (this is to ensure compatibility with future developments in the XML standard). 

Namename of the DTD as specified in the application model. 

Modelname of the DTD's application model. 

## Example: Validate an XML stream 

You can use the Proc statement xmlvalidate to validate an XML stream, even if the DTD for the XML stream is not in your Repository. 

The following operation XVALIDATE validates an XML stream using xmlvalidate: 

    operation XVALIDATE
    params
    numeric I_STATUS : OUT
       string I_STATUSCONTEXT : OUT
       string I_DTD : IN
       string I_XML : IN
    endparams
    
    ; I_DTD is a file path; use the argument /file
    ; to indicate this to xmlvalidate.
    xmlvalidate/file I_XML, I_DTD
    I_STATUS = $procerror
    I_STATUSCONTEXT = $procerrorcontext
    end ; operation XVALIDATE

**Related Information**  

XML Streams