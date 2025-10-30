[📋 Table of Contents](../toc.md)

---

# Inheritance

Inheritance is a mechanism that enables object definitions to use structures and properties defined for other objects so that changes applied in one definition are automatically applied to the objects that use the definition. This makes it possible to define common behavior in one place instead of everywhere that it is used, making it much easier to maintain the application. For example, every component that uses an entity inherits the definitions for that entity.

Uniface recognizes the following types of inheritance:

  * Properties inheritancechanges in the properties of the parent object are automatically applied to the child object, unless the definition is overridden (changed) in the child object. 

  * Overlay inheritanceduring compilation, definitions from the parent object are added to definitions in the child object, resulting in a set of definitions from both objects. If the same definition exists in both parent and child, the child definition is used. Overlay inheritance applies to constants, collection and occurrence triggers, extended triggers, and operations in these triggers.

Inheritance is applied in the application model and in components:

  * Subtype entities inherit from supertype entities and from other subtype entities

  * Components inherit from:

    * Entities defined in the application model. 

    * Component templates used to create the component.

    * Libraries specified for the component

Figure 1. Types of Inheritance. 

  * Pproperties inheritance and Proc overlay inheritance

  * OProc overlay inheritance

![Graphical content.](../images/inheritance_types.jpg)

**Related Information**  

Inheritance from the Application Model

Inheritance from Templates

[Component Template Inheritance](COMPONENT_TEMPLATE_INHERITANCE.md "When you create an attached component using a component template, all properties and Proc code defined at component-level in the template are used in the attached component. Properties are inherited or copied. Inherited properties are linked to the attached component. When inherited properties are changed in the template, they are reflected in the template instance. Copied properties are not.")

Inheritance from Libraries

Trigger Inheritance