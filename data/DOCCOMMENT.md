[📋 Table of Contents](../toc.md)

---

# DOCCOMMENT

Adds an XML comment.

DOCCOMMENT(Comment)

## Parameters

Parameter | Data Type | Direction | Description  
---|---|---|---  
Comment | String | IN | Text to be added inside the comment tags; maximum length is 4096 bytes.  
  
## Return Values

Values returned:

  * 0 Success.

  * 1 Failure. Called in an illegal sequence. No text is added.

## Description

Comments cannot be placed inside an XML element. The DOCCOMMENT operation must therefore follow a STARTDOCUMENT, ENDELEMENT or other DOCCOMMENT operation

  * uxml2->docComment("This is comment AAA")

Result: <!--This is comment-->

  * uxml1->docComment("This is comment%%^BBB")

Result: <!--This is comment BBB-->