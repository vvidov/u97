[📋 Table of Contents](../toc.md)

---

# Corresponding Model and Entity Name

Entity to use if the parameter's data type is Entity or Occurrence.

Attribute | Value  
---|---  
Physical Property Name| UPREFENTITY  
Property Type| reference  
  
## Description

When you work with occurrence and entity parameters, keep in mind that: 

  * All fields in the referenced entity must be defined as In Database. For fields defined as Non-database, no data will be present in the data buffer. 

  * Occurrence and entity parameters use the _analyzed_ model information from ULANA. This means that the model containing the entity must be analyzed, otherwise data will not be present in the data buffer passed to your operation. 

  * An entity or occurrence parameter must be defined as IN/OUT. If the parameter is defined only as OUT, no data is copied into the data buffer. 

**Related Information**  

[Parameters](Parameters.md "Parameters are values that are passed into or out of an operation.")