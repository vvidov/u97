[📋 Table of Contents](../toc.md)

---

# ufputext

Copy data from a program buffer into a Uniface field, allowing the data to exceed the field length. 

short ufputext (unsigned char* field, unsigned char* buffer, short length);

## Parameters

fieldname of a field in your component. To resolve ambiguity, you can qualify the field name with an entity name, for example, field.entity. Instead of the actual field name, you also use the internal bind name as returned by ugetbind.

bufferdata to be copied to the field. This data does not have to be zero-terminated. 

lengthnumber of bytes that should be copied from buffer to field. Use a negative value to indicate that more data is to follow (using additional calls to ufputc). 

## Return Values

Table 1. Values returned by ufput, ufputi, ufputc, and ufputext Value  |  Meaning   
---|---  
-1  |  An error occurred   
0  |  All data was copied to the field   
1  |  There is more data to be copied to the field. Occurs when you have specified a negative Length value.   
  
## Use

Library yrtl

## Description

ufputext is largely equivalent to ufput, but unlike ufput, it is possible for the data to exceed the field length. However, if the field data will be stored, exceeding the field length will lead to a store error later on.

Just like ufput, you can use ufputext in conjunction with ufputc to transfer data to a field in steps. For more information, see ufput.

**Related Information**  

ufput

[ufputc](UFPUTC.md "Copy additional data from a program buffer into a Uniface field.")

ufputi

ugetbind