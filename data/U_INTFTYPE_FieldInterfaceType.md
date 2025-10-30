[📋 Table of Contents](../toc.md)

---

# Field Interface Type

Indicates how the physical storage format of a field is definedas shorthand codes or using a template 

Attribute | Value  
---|---  
Physical Property Name| U_INTFTYPE  
Property Type| choice  
Value | Representation | Description  
---|---|---  
S| Shorthand| Field interface is defined using shorthand codes in the the Field Interface Shorthand property. For more information, see Field Interface Shorthand.  
T| Template|  Field interface is defined in the template specified in the Field Interface Template property. [Field Interface Template](TPLINTF_FieldInterfaceTemplate.md "Field interface template to use for the field")  
  
## Description

An field interface defines the physical storage format used to store the entity in the database. You can define it directly for each field using shorthand codes or define it in a template and then reference the template from the field definition.