[📋 Table of Contents](../toc.md)

---

# FATALERROR

operation activated by the SAX parser when it issues a non-recoverable error.

operation FATALERROR 

params 

   string List: in 

endparams 

Implement your code here

end; FATALERROR operation

## Parameters

Listassociated list identifying the location and nature of the error. The identifiers can be:

  * LINEline number within the XML document where the error occurred

  * COLUMN column number within the XML document where the error occurred

  * MESSAGE error message issued by the parser. If provided by the SAX parser, the following may also be in the list:

    * PUBLICIDpublic identifier of an XML entity

    * SYSTEMIDlocal identifier of an XML entity

## Description

After issuing a fatal error, no other operation of the handler instance will be activated. Instead, PARSE and PARSEFILE return with a negative value. 

If FATALERROR returns a negative value, this value is returned by PARSE and PARSEFILE. Otherwise, they return error -151, <UACTERR_EXCEPTION_THROWN>.