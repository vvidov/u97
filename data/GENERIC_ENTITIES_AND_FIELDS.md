[📋 Table of Contents](../toc.md)

---

# Generic Entities and Fields

Generic entities and fields are placeholders in a component template for component entities and fields. They enable you to create templates that have a generalized, consistent structure and behavior that can then be used by similar components accessing different entities. 

When you create a component using a component template (that is, you create an attached component), you must bind the generic template objects to application model objects or to non-database objects. When bound in an attached component, generic entities and fields inherit the properties from their bound objects, but also retain their own properties.

Default Proc code is not provided for the triggers of generic entities and fields in the component template. You must provide any Proc code that you want attached components to inherit. However, an attached component object inherits only the Proc code of the corresponding generic object of the component template. To have attached components inherit Proc code from generic entities and fields, the attached component variation needs to restored to the model default. 

You can reference generic objects from any trigger in the component template. These references are resolved when you create the attached component. Within the component template, references to generic objects must be enclosed in angle brackets (<>).

Generic entities are automatically bound to the default generic model UGENERIC. The UGENERIC model is reserved for Uniface use, and should not be redefined.

**Related Information**  

[Proc for Generic Objects in Component Templates](Define_Proc_in_a_component_template.md "To create references to generic objects in the Proc modules of your component templates, enclose the names of the generic objects in angled brackets \(< >\).")

[Component Template Inheritance](COMPONENT_TEMPLATE_INHERITANCE.md "When you create an attached component using a component template, all properties and Proc code defined at component-level in the template are used in the attached component. Properties are inherited or copied. Inherited properties are linked to the attached component. When inherited properties are changed in the template, they are reflected in the template instance. Copied properties are not.")