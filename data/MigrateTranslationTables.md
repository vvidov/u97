[📋 Table of Contents](../toc.md)

---

# Migrate Translation Tables

To use user-defined translation tables from earlier Uniface versions with Uniface 9, they must include a meta_Variant definition and be recompiled to ensure that definitions are correctly mapped to Unicode.

Uniface 9 uses Unicode as its internal character set. In earlier versions it used meta character sets identified as Font 0 through 7, with Fonts 5 and 6 being user-defined fonts. Uniface can automaticaly map most characters in meta character sets to Unicode, but it needs to know the external character set that a translation table works with, for example, Western, Japanese, Cyrillic, and so on. The type of translation table must also be explicit.

To migrate translation tables:

  1. Add a meta_Variant definition to the translation table. For more information, see [Meta_Variant](meta_Variant.md "Identifies the meta variant character set for which the current translation table is intended. It ensures that Uniface meta character definitions used in translation table definitions prior to Uniface 9 are automatically mapped to Unicode characters.")..

For keyboard translation tables, it should be the first definition. For device translation tables, it should be the first definition in the device section.

  2. Recompile the table.

At the end of a compilation the number of characters that where mapped and that can not be mapped is reported. For example: 
         
         warning - can't map 1 characters to Unicode
         info - map 220 characters to Unicode

  3. If the compiler produces errors or warnings, correct the definitions.

Uniface may not be able to correctly map characters if a character required by the meta variant character set is defined in Font 5 or 6.

User-defined characters that cannot be mapped are not lost; instead, they are mapped to code points in a private area of Unicode. However, they can only be used if these definitions are included in the translation tables. For example to correctly print this character, the printer translation table must also have a mapping defined. 

In this case, it is recommended that characters be explicitly mapped to Unicode characters. For user-defined characters that have a Unicode representation, it is better to map them to the Unicode character in all translation tables in which the character is used. For user-defined characters that do _not_ have a Unicode representation, it is better to map the characters to the Unicode private use codes E000-F8FF. 

When all characters are explicitly mapped to Unicode, you can set the meta_Variant of the translation table to Unicode.

  4. Recompile the table.

When migrating user-defined translation tables to Uniface 9, you my encounter warnings or errors that prevent the translation table from being compiled.

Table 1. Compilation Warnings and errorsError or Warning | Cause  
---|---  
warning - Table compiled without ^Display or ^Printer meta declaration  warning - Table compiled without ^charset | ^keyboard | ^dbms declaration  | TableType is omitted. Translation table generation is likely to fail.   
Mapping \--> [unmappable font character]  warning - can't map 1 characters to Unicode | Mapping definition is incorrect. For example, a missing character:  ^002^177 3. --> [unmappable font character] Mapping definition is for user-defined characters (Font 5 and 6) that are not found in the specified meta_Variant character set. For example: ^ESC[12p 6.^97 --> [unmappable font character]  
error: 1716 - Keyboard translation table syntax error | For example, there is an extra ^ in front of ^255: ^255^227^255^225^^255^83 ^select^next_word <CTRL><SHIFT>Right   
error: 1127 - Cannot compile keyboard input table TableName. | One or more errors prevent the table from being compiled.  
  
## Example: Mapping User-Defined Characters

For example, a Uniface 8 keyboard translation table inserts character 97 in user-defined font 6 using a special escape mode. 

    ^ESC[12p	6.a
    ^ESC[12p	6.^97

Whether Uniface can map the character depends on the meta variant.

If the meta variant is meta_Cyrillic, this character is known as a "LATIN SMALL LETTER T WITH CARON". In Unicode, this character is located at hexadecimal 0165. To explicitly map the character to Unicode, change the line to: 

    ^ESC[12p	^u0165	^^ LATIN SMALL LETTER T WITH CARON

If the meta variant is Meta_Western (for Western Europe), this character cannot be mapped to Unicode. This is reported as: 

    ^ESC[12p	6.^97    --> [unmappable font character]

and is counted in the summary: 

    warning - can't map 1 characters to Unicode

## What to Do Next

**Related Information**  

Translation Tables

Translation Table Definitions

Keyboard Translation Table Syntax

Device Translation Table Syntax