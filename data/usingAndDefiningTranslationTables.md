[📋 Table of Contents](../toc.md)

---

# Using and Defining Translation Tables

Uniface uses device translation tables to handle output to screens and printers, and keyboard translation tables to handle input from keyboards. For every system supported, Uniface supplies a set of translation tables in the USYS library. These default tables are sufficient in most cases. 

Define your own device translation table if you want to modify how a device works, or address a device that is not yet supported. For example, you may want to use national character sets or color preferences. If a device does not support a certain feature, such as graphic borderlines or color, the device can find a suitable approximation or leave the feature out. 

![Tip icon](../images/tip_icon.jpg)Tip: If you need to define a translation table, it is easier to adapt an existing table than to create a new one from scratch. An existing definition can match your particular device quite closely, if not exactly. 

To use or define tables, you can:

  * Specify the translation tables to use.

  * Copy and adapt an existing translation table.

  * Define a new translation table.

  * Migrate translation tables. For more information, see [Migrate Translation Tables](MigrateTranslationTables.md "To use user-defined translation tables from earlier Uniface versions with Uniface 9, they must include a meta_Variant definition and be recompiled to ensure that definitions are correctly mapped to Unicode.").

**Subtopics**

  * [Specify the Translation Tables to Use](specfyTranslationTables.md)  
You can use assignment settings to specify the translation tables to be used.
  * [Copy and Adapt an Existing Translation Table](adaptExistingTranslationTable.md)  
It is easier to adapt an existing table than to create a new one from scratch. An existing definition can match your particular device quite closely, if not exactly. 
  * [Define a New Translation Table](definingTranslationTables.md)  
Define your own device translation table if you want to modify how a device works, or address a device that is not yet supported. 
  * [Guidelines for Defining Keyboard Translation Tables](Creating_keyboard_translation_tables_IS.md)  
When defining or adapting keyboard translation tables, there are some general guidelines you should follow.

**Related Information**  

Device Translation Table Syntax

Keyboard Translation Table Syntax