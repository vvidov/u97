[📋 Table of Contents](../toc.md)

---

# Use Context

Indicates whether to use the context pointer specified in the C implementation definition. 

Attribute | Value  
---|---  
Physical Property Name| UCNTXT  
Property Type| boolean  
  
## Description

The context pointer addresses the area of memory allocated in the INIT operation of the foreign component. An operation named INIT must exist for the foreign component for this address to be passed successfully.