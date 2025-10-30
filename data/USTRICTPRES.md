[📋 Table of Contents](../toc.md)

---

# Strict Presentation

Indicates that the component layout must reflect that data structure.

Attribute | Value  
---|---  
Physical Property Name| USTRICTPRES  
Property Type| boolean  
  
## Description

Select this property if the component is to be used in a CHUI environment or for printing. It forces the compiler to apply stricter layout rules:

  * Entity and field boundaries cannot overlap

  * Fields must be located inside entities

The behavior enforced by this property is the normal behavior for Uniface prior to Uniface 9.1.01.