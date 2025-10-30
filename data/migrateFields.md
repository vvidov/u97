[📋 Table of Contents](../toc.md)

---

# Migrate Fields

When migrating field definitions, Special Strings are converted to Strings. The setting Action on field syntax (both template and shorthand) and widget properties determines how field definitions (in models, components, and templates) are set when migrating Special Strings to Strings.

You can choose one of the following options:

  * Allow modifications to enforce V8 compatible behavior (the default)

  * Do nothing, resulting in V9 default behavior

## Allow modifications to enforce V8 compatible behavior

The utility examines and converts modeled field definitions, component field definitions, and field template definitions. The details of the field migration are as follows:

  * Syntax definitions for Uniface 8 Special Strings are migrated to Uniface 9 String syntax definitions. Explicitly defined field syntax definitions are preserved during the migration to Uniface 9.

    * Characters Allowedif ASC, DIG, DIM, ENT(), FUL, HID, MUL, NDI, NED, or NUM have been defined, the Characters Allowed behavior is already explicitly defined and no additional migration is required. If none of these is specified, the string fields are migrated with field syntax set to 'MUL'.

    * Start IMEif DIG, NUM, ASC, MUL, DIM, HID, or NED have been defined, the default IME behavior is sufficient and no additional migration is required: DIG, NUM, ASC, MUL, DIM, HID, NED. If none of these is specified, the string fields are migrated with field syntax set to 'NIME'.

    * Carriage Returns allowedif either the NCR or YCR field syntax definition is present, the Carriage Returns allowed setting is explicitly defined and no additional migration is required. If neither is specified, the string field is migrated with field syntax set to 'YCR'.

  * Field properties are determined based on both local and inherited values. If field properties use templates, the templates are consulted for the field property values.

  * Multiline widget propertyIf the Multiline widget property is already set to True for Edit Boxes or Rich Text Boxes, the multiline behavior of the widget is already explicitly defined and no additional migration is required. If the property is not set, the field is migrated to Mulitline=False.

  * If a field syntax template is used in Uniface 8 for both String and Special String fields, a duplicate template is created in Uniface 9 so there is one template for each data type, then each template is updated to accommodate the data type. 

## Do nothing, resulting in V9 default behavior

All Uniface 8 String and Special String fields are examined to see whether they use default behavior. If so, Uniface 9 field syntax and widget properties will be set accordingly, so the default behavior will be the same as in Uniface 8. For more information, see Uniface 9.1: Changes in Default Behavior of String Data Type..