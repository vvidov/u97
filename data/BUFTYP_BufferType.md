[📋 Table of Contents](../toc.md)

---

# Buffer Type

Send buffer type for the component. 

Attribute |  Value  
---|---  
Physical Property Name| BUFTYP  
Property Type| choice  
Value |  Representation |  Description  
---|---|---  
FML| FML|  Fields and their descriptions. Multiple field occurrences are allowed. Data types as in VIEW but excluding int.   
FML32| FML32|  32-bit version of FML.   
VIEW| VIEW|  A struct with C data types char, int, float, double, short, long, and extra types string and carry (for raw data).   
VIEW32| VIEW32|  32-bit version of VIEW.   
CARRAY| CARRAY|  Raw data.   
STRING| STRING|  Null-terminated string.   
  
## Description

If the default component implementation is Uniface, the buffer type is automatically set to FML32 and cannot be modified.