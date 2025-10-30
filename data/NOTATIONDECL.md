[📋 Table of Contents](../toc.md)

---

# NOTATIONDECL

Operation activated by the SAX parser when it encounters a notation declaration in a DTD

operation NOTATIONDECL 

params 

   string Name: in 

   string PublicID: in 

   string SystemID: in 

endparams 

Implement your code here

end; NOTATIONDECL operation

## Parameters

  * Namename of the XML entity

  * PublicIDpublic identifier of the XML entity

  * SystemIDlocal identifier of the XML entity

## Description

For example:

    <!NOTATION JPG SYSTEM "JPeg picture format">

This declaration causes the parser to issue the following call:

    SaxCallHandler.NOTATIONDECL("JPG", "SYSTEM", "JPeg picture format")