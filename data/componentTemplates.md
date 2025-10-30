[📋 Table of Contents](../toc.md)

---

# Component Templates

A component template is a named collection of definitions for a specific type of component. For example, a service component template contains only the definitions appropriate to services. 

Like all components, the component template can contain modeled and non-modeled entities and fields. However, a component template can also contain _generic_ entities and fields, which are bound to modeled entities and fields when an attached component is created using the template. (An _attached component_ is one that is based on a component template.)

Component templates make it easy and faster to define new components. They also ensure consistency when updating certain properties of the template and propagating the modifications to the attached components. 

When you create a component from a template, the component inherits the component-level behavior of the template. If you edit Proc code in the triggers of the template, you must recompile all components built from that template. This ensures that your updates are reflected in the components that use it. Changes to entities and fields in a template are not inherited by the attached components.

**Subtopics**

  * Component Template Inheritance  
When you create an attached component using a component template, all properties and Proc code defined at component-level in the template are used in the attached component. Properties are inherited or copied. Inherited properties are linked to the attached component. When inherited properties are changed in the template, they are reflected in the template instance. Copied properties are not.
  * Generic Entities and Fields  
Generic entities and fields are placeholders in a component template for component entities and fields. They enable you to create templates that have a generalized, consistent structure and behavior that can then be used by similar components accessing different entities. 
  * Proc for Generic Objects in Component Templates  
To create references to generic objects in the Proc modules of your component templates, enclose the names of the generic objects in angled brackets (< >).
  * Defining Component Templates  
Defining component templates is the same as defining components of the same type, except that you can define _generic_ entities and fields. 
  * [Using Component Templates](Apply_a_component_template.md)  
When you use a template to build a component, all generic objects must be bound to a model or dummy object. Model entities and fields in a component template do not need to be bound .

**Related Information**  

Inheritance from Templates