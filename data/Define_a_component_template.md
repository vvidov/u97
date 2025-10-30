[📋 Table of Contents](../toc.md)

---

# Defining Component Templates

Defining component templates is the same as defining components of the same type, except that you can define _generic_ entities and fields. 

Component templates are specific to the type of component, thus a form component template can only be used for forms. 

To define a component template:

  1. Choose Editors ► Templates and the type of component, for example, Form. 

  2. Create a new component template and define its component and window properties.

Use the Component  properties to define characteristics without the use of additional Proc code.

Defining the component behavior, you can predefine restrictions and uses for the component. For example, you can prevent your users from updating any data in a form component. 

  3. Define the component entities and fields and their properties. 

The default model for entities in component templates is UGENERIC, which is used to define generic entities and fields. These can be bound to specific entities and fields in the application model when the template is used to create a component.

You can also use modeled entities and fields.

![Note icon](../images/note_icon.gif)Note: If you change the component data structure, it is not propagated to any of its instances.

  4. If applicable, define the component layout. 

  5. Specify Proc code in triggers.

Consider the component type for which the template will be used. For example, a service component template should not contain Proc statements such as askmess or edit.

For information on defining specific types of component templates, such as for a server page or a service, also read the documentation about that component type.

**Related Information**  

[Component Templates](componentTemplates.md "A component template is a named collection of definitions for a specific type of component. For example, a service component template contains only the definitions appropriate to services.")

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")

Generic Entities and Fields

[Define the Data Structure of Forms and Reports](defineComponentEntities.md "Component entities specify the data accessed by a component. For forms and reports, you define component entities and data structure using the layout editor.")