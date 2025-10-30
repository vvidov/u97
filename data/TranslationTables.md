[📋 Table of Contents](../toc.md)

---

# Translation Tables

To mediate between itself and the external environment, Uniface uses _translation tables_. Translation tables provide input and output mappings between platform-specific device codes and Uniface functions, and between external and internal character sets. Uniface provides translation tables for the platforms it supports, but you can customize these or use them to create your own tables.

Translation tables are compiled sets of definitions that map platform-specific input and output codes to Uniface internal meta codes. All interaction with input and output devices is table-driven. This allows Uniface to work with a wide variety of devices without knowing the details for each one. 

There are four types of translation table, which are classified as either _keyboard translation tables_ , which handle input data streams from keyboards and databases, or as _device translation tables_ , which handle ouput data streams to screens and printers. 

Table 1. Types of Translation TableType | Description  
---|---  
device translation tables | Map Uniface logical functions and meta characters to output device functions  
Display | Map Uniface logical functions and meta characters to device display code  
Printer  | Map Uniface logical functions and meta characters to printer code   
keyboard translation tables | Map input codes to Uniface logical function codes and meta characters  
Keyboard  | Map keyboard codes to Uniface logical function codes and meta characters  
DBMS | Map meta code to meta code. DBMS translation tables provide database translation capability for fields in form components.  
  
For every system supported, Uniface supplies a set of translation tables in the Dynamic Object Library usys.dol. These should be sufficient in most cases. If the translation table you require is not present, you can define your own. It is usually much easier to copy an existing table and modify it, than to define an entirely new one yourself. The translation table definitions belong to the USYS library and are available in usource.xml.

**Subtopics**

  * [Translation Table Definitions](TranslationTableDefinitions.md)  
Each definition in a translation table consist of a single line of up to 1024 characters arranged in three columns. Most definitions are mappings that contain an external definition, its equivalent Uniface definition, and an optional description. In device translation tables, definitions are grouped into sections. Both device and keyboard translation tables include a definition specifying the meta variant and the type of translation table.
  * [Device Translation Tables](Device_translation_tables_IS.md)  
Device translation tables handle output to screens and printers. They map Uniface logical functions onto device functions, making it possible for Uniface to support a wide variety of hardware platforms, including their output devices. 
  * [Keyboard Translation Tables](Keyboard_translation_tables_IS.md)  
A keyboard translation table maps a sequence of input codes received from a keyboard or database to logical function codes and characters recognized by Uniface.
  * Database Translation Tables  
Database translation tables convert character strings during database input or output. This makes it posible to display characters stored in the database that are normally not visible (such as typesetting codes), or to store a key entered in a field as another string.
  * Using and Defining Translation Tables  
Uniface uses device translation tables to handle output to screens and printers, and keyboard translation tables to handle input from keyboards. For every system supported, Uniface supplies a set of translation tables in the USYS library. These default tables are sufficient in most cases. 

**Related Information**  

[Meta Character Sets](Character_sets_IS.md "Meta character sets are used for translating installable character sets and defining translation tables. In earlier versions of Uniface, meta character sets were used as internal character sets instead of Unicode.")