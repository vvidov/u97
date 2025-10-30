[📋 Table of Contents](../toc.md)

---

# Keyboard Translation Table Syntax

Keyboard translation tables map input codes from keyboards or database to logical Uniface functions and characters.

    {^^ CommentText}
    meta_Variant ^keyboard | ^dbms {Description}
    CharacterMappings

Each character mapping has the following syntax:

CodeSequence ^Mnemonic | {FontNumber.}Character {Description}

## Arguments

  * ^^CommentTexttwo carets (^^) anywhere on a line indicate a comment line.

  * [Meta_Variant](meta_Variant.md "Identifies the meta variant character set for which the current translation table is intended. It ensures that Uniface meta character definitions used in translation table definitions prior to Uniface 9 are automatically mapped to Unicode characters.")

  * CharacterMappingsone or more lines containing up to 1024 characters mapping a sequence of keyboard codes to a Uniface function or meta character

  * CodeSequencecharacter sequences sent by the keyboard. Consult the keyboard documentation for details.

  * MnemonicUniface function represented by a supported Uniface mnemonic or internal code. They can be entered in uppercase or lowercase. It is recommended that you always precede a Uniface function with a caret (^), since it is mandatory when mapping several Uniface functions to a single set of keyboard codes and it improves the clarity of the definitions.

  * FontNumberoptional; if omitted, the default is Font 0\. 

  * Characterliteral character, its decimal value, or a Unicode ID. For example, the positions 1.A and 1.^065 are equivalent. 

  * Descriptionoptional comments 

## Description

Use keyboard translation tables to define mappings for:

  * [Structure Editor Function Mappings](UNIFACE_structure_editor_functions.md)

  * [Default Key Combinations](Defining_the_default_key_combinations.md "A complete set of keystroke combinations is available in all the keyboard translation tables supplied in the USYS library. These keystroke combinations are defined by the macro ^GOLD_BASE_SET and are the same for every keyboard, unless they are not defined in the keyboard translation table being used. These, or default mappings of your own, should be included in any keyboard translation table you create.")

  * [Macro Definitions](Macros.md "The translation table compiler supports up to ten macros, ^M0 through ^M9, for commonly-used combinations.")

  * [User Key Definitions](Defining_user_keys.md)

Uniface reads the definitions in a keyboard translation table sequentially from top to bottom. If any key is defined more than once, the last (lowest in table) is used. If your definitions are being ignored, check to make sure that your settings are not being overridden later on in the table. 

## Example: MswinX_Latin1

The MswwinX_Latin1 keyboard translation table contains the following content. Ellipsis (...) indicated information that has been left out for the sake of brevity. You can examine the complete table in the Uniface Development Environment.

    Meta_western     ^keyboard
    ^^ Keyboard translation table: MSWINX
    
    ^^ Characterset
    ^^	Windows ANSI_CHARSET, 8-bit
    
    ^^ Prefixes
    ^^	None	ANSI Character
    ^^	^128	Function
    ^^	^129	Function, Shift
    
    ^^ ... snipped here
    
    ^^ Base definitions: Gold is Gray +
    
    ^136+^SP		^SUPER
    ^136+			^GOLD
    ^CHR			GOLD_BASE_SET
    
    ^^ Printable characters
    
    ^CHR			FONT_0		32-126	ASCII/ANSI 7 bit
    ^CHR/8			FONT_1		160-254 ANSI 8 bit
    
    ^^ almost common in mswin3/mswinx to map the 0x80 - 0xA0 control range
    
    ^144^128	^u20AC     ^^EURO SIGN
    ^144^129	^u0403     ^^CYRILLIC CAPITAL LETTER GJE
    ^144^130	^u201A     ^^SINGLE LOW-9 QUOTATION MARK
    ^144^131	^u0192     ^^LATIN SMALL LETTER F WITH HOOK
    ^144^132	^u201E     ^^DOUBLE LOW-9 QUOTATION MARK
    ^144^133	^u2026     ^^HORIZONTAL ELLIPSIS
    ^144^134	^u2020     ^^DAGGER
    ^144^135	^u2021     ^^DOUBLE DAGGER
    
    ^^ ... snipped here
    
    	^^ Left+Right click is Detail
    ^128^163		^DETAIL
    
    	^^ Other mouse buttons unassigned
    ^128^164		^NUL		M click
    ^128^173		^NUL		L+R dblclk
    ^128^174		^NUL		M dblclk
    ^129^163		^NUL		L+R shift-click
    ^129^164		^NUL		M shift-click
    
    ^^ END

**Subtopics**

  * [Structure Editor Function Mappings](UNIFACE_structure_editor_functions.md)  

  * [Keyboard Codes](KEYBOARD_CODES.md)  

  * [Default Key Combinations](Defining_the_default_key_combinations.md)  
A complete set of keystroke combinations is available in all the keyboard translation tables supplied in the USYS library. These keystroke combinations are defined by the macro ^GOLD_BASE_SET and are the same for every keyboard, unless they are not defined in the keyboard translation table being used. These, or default mappings of your own, should be included in any keyboard translation table you create.
  * [User Key Definitions](Defining_user_keys.md)  

  * [Macro Definitions](Macros.md)  
The translation table compiler supports up to ten macros, ^M0 through ^M9, for commonly-used combinations. 

**Related Information**  

[Keyboard Translation Tables](Keyboard_translation_tables_IS.md "A keyboard translation table maps a sequence of input codes received from a keyboard or database to logical function codes and characters recognized by Uniface.")