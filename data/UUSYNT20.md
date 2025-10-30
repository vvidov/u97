[📋 Table of Contents](../toc.md)

---

# Define Field Syntax Template

Define a field syntax template for use in subsequent field syntax definitions.

The restrictions determine the checks and formatting that Uniface performs on modified fields at run time. 

## Fields

  * Template [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Format](FST_FIELD_FORMAT.md "Specify the syntax check to be carried out on data entered into the field at run time.")

  * [Edit](EDIT_DATA.md "Specify whether a user can edit the data in the field.")

  * [Display](DISPLAY_DATA.md "Specify whether the data in the field should be displayed.")

  * [Prompt](PROMPT.md "Specify whether the field is included in the prompting sequence.")

  * [Dimmed](DIMMED.md "Specify whether the field is available to the user.")

  * [Uppercase](UPPERCASE.md "Specify whether data in this field is converted to uppercase as the user enters or leaves it.")

  * [Lowercase](LOWERCASE.md "Specify whether data in this field is converted to lowercase as the user enters it or leaves the field.")

  * [Mandatory](MANDATORY.md "Specify whether the field is mandatory.")

  * [Overstrike](OVERSTRIKE.md "Specify whether data is entered in this field in Overstrike or Insert mode.")

  * [Auto Jump](AUTO_JUMP.md "Specify whether the cursor automatically jumps to the next field in the prompt sequence when the field is full.")

  * [Minimum Field Length](MIN_FIELD_LENGTH.md "Minimum number of characters allowed for data in this field.")

  * [Maximum Field Length](MAX_FIELD_LENGTH.md "The maximum number of characters allowed for data in this field.")

  * [Characters Allowed](CHARACTERS_ALLOWED.md "Characters that can be used in the field.")

  * [Use IME for input](Use_IME_for_input.md "Use the language-specific input mode in the Input Method Editor.")

**Related Information**  

[Field Syntax](Field_syntax.md "Field syntax defines the input format for data, including the entry format \(for example, 1-Dec-05 or 20051201\), the allowed characters, and whether fields are mandatory or read-only.")

Field Syntax Shorthand

[Templates](templates.md "Templates are development objects that make it possible to reuse and dynamically inherit object properties and code. This can speed application development and simplify component maintenance. Templates also make it possible to apply standards and guidelines and to implement generic presentation and behavior definitions.")

[Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")