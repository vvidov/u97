[📋 Table of Contents](../toc.md)

---

# Entity Interface Type

Indicates how the physical storage format of an entity is defined - as shorthand codes or using a template

Attribute | Value  
---|---  
Physical Property Name| UENT_INTFTYPE  
Property Type| choice  
Value | Representation | Description  
---|---|---  
S| Shorthand| Entity interface is defined using shorthand codes in the the Entity Interface Shorthand property. For more information, see [Entity Interface Shorthand](EntityInterfaceShorthand_UENT_INTF.md "Entity interface definition specifying the physical storage format of the entity in the database").  
T| Template|  Entity interface is defined in the template specified in the Entity Interface Template property. For more information, see [Entity Interface Template](EntityInterfaceTemplate_TPLGINTF.md "Entity interface template to use for this entity").  
  
## Description

An entity interface defines the physical storage format used to store the entity in the database. You can define it directly for each entity using shorthand codes or define it in a template and then reference the template from the entity definition.

**Related Information**  

[Entity Interfaces](entityInterfaces.md "An entity interface defines the physical storage format of an entity in a database.")