[📋 Table of Contents](../toc.md)

---

# Length

Length of the string for parameter data types

Attribute | Value  
---|---  
Physical Property Name| UIPLENGTH  
Property Type| range  
  
## Description

The value can be from 1 to 2147483647, depending on the data type 

Ensure that the maximum length of the foreign data type matches the maximum length of the Uniface data type, as indicated in the following table. 

Table 1. Data types and their allowed string lengths Data type  | Interface  | Allowed values for C and COM implementations  | Allowed values for all other implementations   
---|---|---|---  
String  |  char* |  2 to 10240000  |  2 to * (unlimited)   
Raw  |  char* |  1 to 10240000  |  1 to * (unlimited)   
Numeric  |  char* |  1 to 32  |  1 to 32   
Float  |  char* |  1 to 32  |  1 to 32   
  
Do not enter values outside of the these ranges. If you do this, the activate statement will fail ($procerror returns <UACTERROR_NO_OPERATION>). 

**Related Information**  

[Parameters](Parameters.md "Parameters are values that are passed into or out of an operation.")

[activate](activate.md "Starts an operation on a specified component.")