[📋 Table of Contents](../toc.md)

---

# UBase64Enc

Encode a null terminated string in Base64 format. 

extern long UBase64Enc(const unsigned char *In, unsigned char *Out, long OutMaxLen);

## Parameters

Parameter | Direction | Description  
---|---|---  
In | IN | UTF8 string that is to be encoded  
Out | OUT | Base64 encoded result  
OutMaxLen | IN | Maximum number of bytes that can be written to Out  
  
## Return Values

Table 1. Values Returned Value  |  Meaning   
---|---  
< 0 | Not all characters have been encoded. (-1 x ReturnValue) have been encoded.  
0  | Failed to encode in base64  
> 0  | All characters have been encoded. The value is the actual length of the output data.  
  
## Use

Library uenc

## Description

This function is useful for creating security drivers that need to encode and decode data.

**Related Information**  

[UBase64Dec](UBase64Dec.md "Decode a null terminated Base64 encoded string to string.")