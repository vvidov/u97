[📋 Table of Contents](../toc.md)

---

# Wide Character Packing Code (W)

The W (wide character) packing code is used for Unicode characters.

Wn can contain n characters regardless how many bytes are needed for the characters.

Some databases support only Unicode BMP (Basic Multilingual Plane ), or do not support Unicode at all. To control the behavior of the W packing code in such circumstances, you can use the Wide Character Behavior property of the entity interface or the assignment setting $WIDE_CHAR_BEHAVIOR.

![Note icon](../images/note_icon.gif)Note: Setting the assignment setting or property to use the character set, switches the W packing code to a C packing code, in which case you must also set the $DEF_CHARSET assignment setting or Character Set entity interface property.

**Related Information**  

[Packing Codes for Unicode](String_Packing_Code_for_Unicode.md "By default, the W packing code is for Unicode characters. The U* packing code can also be used for holding Unicode characters. If the entity character set is Unicode, the C packing code can also be used for Unicode characters.")

[Character Packing Code (C)](Character_packing_code_C.md "The C packing code is used for String data types.")

[Packing Codes for Other Data](Packing_codes_for_other_data1.md "String, Image, and Raw data can be mapped to a variety of packing codes, including W for Unicode characters.")

[Wide Character Behavior](WideCharacterBehavior.md "Specify the character set used for String fields with the W packing code.")

[$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md "Specify the character set used for String fields with the W packing code.")

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")