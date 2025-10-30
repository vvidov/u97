[📋 Table of Contents](../toc.md)

---

# Literal Name

Case-sensitive name for the operation for non-Uniface implementations.

Attribute | Value  
---|---  
Physical Property Name| ULITOPERNAM  
Property Type| single-line string  
  
## Description

Uniface maps the operation name to the literal name. 

The literal name should be a maximum of 64 characters. All NLS characters are valid, but the first character must be a letter. 

For C implementations only, Uniface generates the default name ComponentName_OperationName to ensure that it is unique.