[📋 Table of Contents](../toc.md)

---

# ERROR

Operation activated by the SAX parser when it issues a recoverable error.

operation ERROR 

params 

   string List: in 

endparams 

Implement your code here

end; ERROR operation

## Parameters

Listassociated list identifying the location and nature of the error. The identifiers can be:

  * LINEline number within the XML document where the error occurred

  * COLUMN column number within the XML document where the error occurred

  * MESSAGE error message issued by the parser. If provided by the SAX parser, the following may also be in the list:

    * PUBLICIDpublic identifier of an XML entity

    * SYSTEMIDlocal identifier of an XML entity

## Return Values

If ERROR returns a non-negative value, the error is recovered from and parsing continues. 

## Description

Use getitem/id to retrieve individual items from this list.