[📋 Table of Contents](../toc.md)

---

# Templates

Templates are development objects that make it possible to reuse and dynamically inherit object properties and code. This can speed application development and simplify component maintenance. Templates also make it possible to apply standards and guidelines and to implement generic presentation and behavior definitions.

Templates and model definitions maintain a parent-child link with the objects using those definitions. By changing the template, you can have the change applied in all the objects that use the template. This makes it possible to manage changes efficiently.

Uniface enables you to define the following templates: 

  * Field interface templatenamed collection of values for a field interface, which define the physical storage format of the field in the database. 

  * Field syntax templatenamed collection of values for the field syntax, which defines how a user can enter data in the field.

  * Field layout templatenamed collection of values for the field layout, which determines how Uniface formats the data in a field for display. 

  * Field templatenamed collection of values for a field, including the contents of triggers. Field templates also include definitions for field layout, field syntax, and field interface, all of which can be provided by appropriate templates.

  * Entity interface templatenamed collection of values for an entity interface, which describes the physical storage format of an entity. For example, the entity interface definition specifies a character set, the length of each record, and so on. 

  * Component templatesa named collection of definitions for a specific type of component. For example, a service component template contains only the definitions appropriate to services. The entities, fields, and processing rules in a component template can be generic, meaning that they are unnamed and undefined. When applied to a component, the generic definitions are replaced by the component-specific definitions. 

**Subtopics**

  * [Inheritance from Templates](templateInheritance.md)  
Except for component templates, changes made in templates are not automatically applied to objects that were created using the template. 
  * [Defining Templates](definingTemplates.md)  
Define templates when you have patterns for data formatting, code modules, property values, and layout that you plan to reuse in many components.
  * [Defining Field Interface Templates](definingFieldInterfaceTemplates.md)  
A field interface template is a named collection of values for a field interface, which defines the physical storage format of the field in the database.

**Related Information**  

[Field Interfaces](fieldInterfaces.md "A field interface defines the physical storage format of the field in the database. Field interface definitions can consist of simple requests to use DBMS defaults, or they may be complex definitions for variable-length techniques, subfields, and so on.")

[Field Syntax](Field_syntax.md "Field syntax defines the input format for data, including the entry format \(for example, 1-Dec-05 or 20051201\), the allowed characters, and whether fields are mandatory or read-only.")

[Field Layout](fieldLayout.md "Field layout specifies how Uniface formats the data in a field for display. For example, the layout of the day, month, and year in a date field can be displayed in different formats, such as: TUE-18-JUL-1974, 18/07/74, 18-JUL-74.")

[Component Templates](componentTemplates.md "A component template is a named collection of definitions for a specific type of component. For example, a service component template contains only the definitions appropriate to services.")

[Defining Templates](definingTemplates.md "Define templates when you have patterns for data formatting, code modules, property values, and layout that you plan to reuse in many components.")