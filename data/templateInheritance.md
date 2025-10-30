[📋 Table of Contents](../toc.md)

---

# Inheritance from Templates

Except for component templates, changes made in templates are not automatically applied to objects that were created using the template. 

Unlike inheritance from models and supertype entities, changes made in most templates are not automatically applied to objects that were created using the template. Only objects created after the template modification inherit the change. 

However, inheritance from component templates is different. A component that was created from a component template inherits the following from the template:

  * Component-level constants

  * Component-level properties 

  * Component-level triggersall Proc code 

During compilation, Uniface applies overlay inheritance to constants in each trigger and to component operations. 

**Related Information**  

[Inheritance](inheritance_1.md "Inheritance is a mechanism that enables object definitions to use structures and properties defined for other objects so that changes applied in one definition are automatically applied to the objects that use the definition. This makes it possible to define common behavior in one place instead of everywhere that it is used, making it much easier to maintain the application. For example, every component that uses an entity inherits the definitions for that entity.")

[Component Template Inheritance](COMPONENT_TEMPLATE_INHERITANCE.md "When you create an attached component using a component template, all properties and Proc code defined at component-level in the template are used in the attached component. Properties are inherited or copied. Inherited properties are linked to the attached component. When inherited properties are changed in the template, they are reflected in the template instance. Copied properties are not.")