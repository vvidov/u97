[📋 Table of Contents](../toc.md)

---

# SetToList

Specify one or more email addresses of recipients of the email message.

SetToList (ToList)

## Parameters

Parameter |  Type |  Direction |  Description  
---|---|---|---  
ToList |  string |  In |  Uniface list of email addresses, with GOLD ; as the separator; maximum of 10240 bytes  
  
## Return Values

Table 1. Values returned in $statusValue | Description  
---|---  
0 | Operation succeeded.  
-18 | Memory allocation error.  
<0 | An error occurred  
  
## Description

     mailApiHandle->SetToList(TO.MESSAGE.NM)