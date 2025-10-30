[📋 Table of Contents](../toc.md)

---

# Define Keyboard Translation Table

Define or modify a keyboard translation table. 

The keyboard translation tables supplied with Uniface are in the library USYS. At installation time, compiled versions of these tables are located in USYS:usys.dol.

![Note icon](../images/note_icon.gif)Note:  The source definitions must be installed in the USOURCE.DICT entity before you can modify these tables. 

## Fields

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Definition](UTABLETEXT_Definition.md "Text defining the translation table")

## How to

  * [Define a New Translation Table](definingTranslationTables.md "Define your own device translation table if you want to modify how a device works, or address a device that is not yet supported.")

**Related Information**  

[Keyboard Translation Tables](Keyboard_translation_tables_IS.md "A keyboard translation table maps a sequence of input codes received from a keyboard or database to logical function codes and characters recognized by Uniface.")

[Database Translation Tables](Using_keyboard_tables_for_database_I_O_IS.md "Database translation tables convert character strings during database input or output. This makes it posible to display characters stored in the database that are normally not visible \(such as typesetting codes\), or to store a key entered in a field as another string.")