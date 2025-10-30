[📋 Table of Contents](../toc.md)

---

# xmlstream

Uniface data type containing well-formed XML.

xmlstream [DTD:DTDName] ParamName : Direction

xmlstream VariableName

## Parameters

DTDNamestring, component constant, component variable, or global variable that evaluates to the name of the DTD that defines the structure of XML stream. DTDName has the format: 

LiteralDTDName{.LiteralModelName} 

LiteralDTDName is the literal DTD name defined in the application model specified by LiteralModelName. 

## Use

Use in params and variables blocks to define the data type of a parameter or variable. The data type can also be selected when defining fields, global variables, and component variables.

## Description

XML data can be transferred between the xmlstream parameters and the component's external data structure with xmlsave and xmlload. In this case the XML must conform to the Uniface DTD for component data.

The xmlstream data type can also be used when transforming data from and to Structs using xmlToStruct and structToXML.

## Example: Public Operation with XML Stream

    public operation getAccounts
    params
       xmlStream [dtd:account.olb] x: inout
    endparams
    
    xmlLoad x, "dtd:account.olb"
    retrieve/e "accountSsv.olb"
    xmlSave x, "dtd:account.olb"
    
    end; operation getAccounts

**Related Information**  

XML Streams

XML Constructs

Declarative XML Handling

Structs for XML Data

APIs for XML Handling

xmlsave

xmlload

xmlToStruct

structToXml