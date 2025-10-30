[📋 Table of Contents](../toc.md)

---

# UBase64Dec

Decode a null terminated Base64 encoded string to string. 

extern long UBase64Dec(const unsigned char *In, unsigned char *Out, long OutMaxLen);

## Parameters

Parameter | Direction | Description  
---|---|---  
In | IN | Base64 encoded string that is to be decoded  
Out | OUT | Decoded result   
OutMaxLen | IN | Maximum number of bytes that can be written to Out  
  
## Return Values

Table 1. Values Returned  Value  |  Meaning   
---|---  
< 0 | Not all characters have been decoded. (-1 x ReturnValue) have been decoded.  
0  | Failed to decode in base64  
> 0  | All characters have been decoded. The value is the actual length of the output data.  
  
## Use

Library uenc

## Description

This function is useful for creating security drivers that need to encode and decode data.

**Related Information**  

UBase64Enc