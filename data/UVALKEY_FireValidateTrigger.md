[📋 Table of Contents](../toc.md)

---

#  Validate

Indicates whether the key field is to be validated automatically.

Attribute | Value  
---|---  
Physical Property Name| UVALKEY  
Property Type| boolean  
  
## Description

If this property is cleared, the selected key field can only be validated by explicitly using the validatekey statement. For example: 

    validatekey "MyEnt","MyCandidateKey" 

For primary keys, this option is always selected.