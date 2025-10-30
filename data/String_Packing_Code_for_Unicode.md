[📋 Table of Contents](../toc.md)

---

# Packing Codes for Unicode

By default, the W packing code is for Unicode characters. The U* packing code can also be used for holding Unicode characters. If the entity character set is Unicode, the C packing code can also be used for Unicode characters.

Fields with data type String can be used for Unicode. If a string field is a Unifield, it can hold bold, italic, and underline characters. 

## W Packing Code

By default, if a string field uses the W packing code, it can contain any Unicode character. However, some databases support only Unicode BMP (Basic Multilingual Plane ), or do not support Unicode at all. 

To control the behavior of the W packing code in such circumstances, you can use the assignment setting $WIDE_CHAR_BEHAVIOR to set the behavior of all W String fields in your application. To set the behavior of W String fields in a specific entity, use the Wide Character Behavior property of the entity interface. 

The value of Wide Character Behavior  overrides the $WIDE_CHAR_BEHAVIOR setting. 

![Note icon](../images/note_icon.gif)Note: Setting the assignment setting or property to use the character set, switches the W packing code to a C packing code, in which case you must also set the $DEF_CHARSET assignment setting or Character Set entity interface property.

## U* Packing Code

It is possible to store Unicode data in fields with a U* packing code by setting the $META_IN_TRX assignment setting to 0. This causes the data to be stored in XML format, therefore, it can be used for holding Unicode characters.

## C Packing Code

The C packing code is used for characters in an installable character set. This can be specified using the Character Set property of the entity interface, or the $DEF_CHARSET (if the Character Set is (default).

If the specified character set is Unicode, the C String fields are also used for Unicode characters.

**Related Information**  

Unicode

Wide Character Packing Code (W)

TRX Character Packing Codes (U, VU, and SU)

[Character Packing Code (C)](Character_packing_code_C.md "The C packing code is used for String data types.")

[$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md "Specify the character set used for String fields with the W packing code.")

Wide Character Behavior

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")

[Character Set](CHARACTER_SET.md "Character set used for storing the entity in the database.")

[$META_IN_TRX](META_IN_TRX.md "Set the data storage format of String fields with the U* packing code to XML or TRX.")