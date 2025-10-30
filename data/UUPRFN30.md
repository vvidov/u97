[📋 Table of Contents](../toc.md)

---

# Presentation Preferences

Define the preferences for starting the Development Environment, confirming selected actions, and choosing the default input for entity and field definitions.

## Preferences

Start Page

Choose the Application Type to be selected when the Uniface Development Environment is started. This ensures that you have immediate access to the most frequently-used editors. 

For example, Desktop applications need the Form and Report editors, whereas Web applications need the Dynamic and Static Server Page editors.

Start Editor

Optionally, you can select an editor to be automatically opened instead of the Start Page.

For example, if you have selected Desktop as your default application type, you can select the Form Editor to be opened when the Development Environment is started.

Default Definition Format

Specify whether Shorthand or Template is displayed as the default for interface, syntax, and layout definitions in entities and fields. The default is Template.

![Tip icon](../images/tip_icon.jpg)Tip: Especially for field definitions, templates provide a fast and easy way to define consistent definitions for the same types of fields. For more information, see [Templates](templates.md "Templates are development objects that make it possible to reuse and dynamically inherit object properties and code. This can speed application development and simplify component maintenance. Templates also make it possible to apply standards and guidelines and to implement generic presentation and behavior definitions.").

Confirmation Level

Specify whether Uniface prompts for confirmation when you delete an object in single-object forms (such as Define Global Proc) or clear a form after modifying data in multiple-object forms (such as Define Global Variable).

**Related Information**  

[Uniface Preferences](PREFERENCES.md "Uniface lets you customize some aspects of the Uniface Development Environment, depending on your permissions.")

[Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.")

[Field Syntax](Field_syntax.md "Field syntax defines the input format for data, including the entry format \(for example, 1-Dec-05 or 20051201\), the allowed characters, and whether fields are mandatory or read-only.")

[Field Layout](fieldLayout.md "Field layout specifies how Uniface formats the data in a field for display. For example, the layout of the day, month, and year in a date field can be displayed in different formats, such as: TUE-18-JUL-1974, 18/07/74, 18-JUL-74.")

[Field Interfaces](fieldInterfaces.md "A field interface defines the physical storage format of the field in the database. Field interface definitions can consist of simple requests to use DBMS defaults, or they may be complex definitions for variable-length techniques, subfields, and so on.")