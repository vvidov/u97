[📋 Table of Contents](../toc.md)

---

# Wide Character Behavior

Specify the character set used for String fields with the W packing code.

Attribute | Value  
---|---  
Physical Property Name| U_WIDECHAR  
Property Type| uchoice  
Dynamic?| N  
Default value| Unicode  
Value | Description  
---|---  
(default)| Default is Unicode  
Unicode| Full range of Unicode character set (Default)  
BMP| Basic Multilingual Plane. Unicode character set ranging from 0000 to FFFF.  
Use Character Set| Switches the W packing code to the C packing code  
  
By default, the W packing code is used for Unicode. If the database does not support Unicode, or it supports only Unicode BMP, use this setting to change its behavior. 

If you set this property to Use Character Set, you must also set the value of the Character Set property or the $DEF_CHARSET assignment setting.

The Wide Character Behavior property overrides the value given by the [$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md "Specify the character set used for String fields with the W packing code.") assignment setting.

**Related Information**  

[Packing Codes for Unicode](String_Packing_Code_for_Unicode.md "By default, the W packing code is for Unicode characters. The U* packing code can also be used for holding Unicode characters. If the entity character set is Unicode, the C packing code can also be used for Unicode characters.")

[Unicode](Unicode.md "Unicode is an industry standard designed to allow text and symbols from all languages to be consistently represented and manipulated by computers.")

[Character Set](CHARACTER_SET.md "Character set used for storing the entity in the database.")