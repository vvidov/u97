[📋 Table of Contents](../toc.md)

---

# Inheritance from the Application Model 

When a component uses entities defined in the application model, it inherits definitions from the application model.

The following definitions are inherited:

  * All field definitions, including field names and their order

  * All key definitions

  * Relationships between entities

  * Compile-time constants

  * All entity properties 

  * All field properties 

  * Entity triggersAll Proc code contained in entity-level triggers

  * Field triggersAll Proc code contained in field-level triggers

During compilation, Uniface applies overlay inheritance to the following objects in the component: 

  * Constants in each trigger 

  * Collection operations 

  * Occurrence operations 

  * Entity-level extended triggers 

  * Field-level extended triggers 

**Related Information**  

[Inheritance](inheritance_1.md "Inheritance is a mechanism that enables object definitions to use structures and properties defined for other objects so that changes applied in one definition are automatically applied to the objects that use the definition. This makes it possible to define common behavior in one place instead of everywhere that it is used, making it much easier to maintain the application. For example, every component that uses an entity inherits the definitions for that entity.")