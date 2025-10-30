[📋 Table of Contents](../toc.md)

---

# Define a New Translation Table

Define your own device translation table if you want to modify how a device works, or address a device that is not yet supported. 

For example, you may want to use national character sets or color preferences. If a device does not support a certain feature, such as graphic borderlines or color, the device can find a suitable approximation or leave the feature out. 

![Note icon](../images/note_icon.gif)Note: Defining a complete table is difficult and should only be tackled by someone experienced in this area. 

![Tip icon](../images/tip_icon.jpg)Tip: If you need to define a translation table, it is much easier to copy and adapt an existing table than to create a new one from scratch. An existing definition can match your particular device quite closely, if not exactly. See [Copy and Adapt an Existing Translation Table](adaptExistingTranslationTable.md "It is easier to adapt an existing table than to create a new one from scratch. An existing definition can match your particular device quite closely, if not exactly.").

To define a translation table:

  1. Contact the device's distributor for a list of the control characters the device uses.

  2. Choose Utilities ► Deployment, then Device Tables or Keyboard Tables (depending on the type of translation table). Select the library to contain the table.

![Note icon](../images/note_icon.gif)Note:  Do not define the table in the USYS default library. It contains the standard definitions delivered with Uniface, and tables defined in this library may be overwritten when a new release of Uniface is installed. 

  3. Provide a name that corresponds to the output device or keyboard.

For example, VT200 for a VT200 terminal, or FX80 for an FX80 printer. 

  4. In the Definition enter contents of the translation table. 

For information on the syntax and mnemonics of translation tables, see Device Translation Table Syntax and Keyboard Translation Table Syntax.

  5. Compile the table.

The compiled definitions are stored in the UOBJ.TEXT entity in the Repository. 

  6. Move the compiled definitions to the Dynamic Object Library USYS:uobj.dol using the /dol command line switch . 

## What to Do Next

Once a table has been defined, you can import it into other Uniface installations. 

**Related Information**  

Translation Tables

[Guidelines for Defining Keyboard Translation Tables](Creating_keyboard_translation_tables_IS.md "When defining or adapting keyboard translation tables, there are some general guidelines you should follow.")