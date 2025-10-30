[📋 Table of Contents](../toc.md)

---

# Character Packing Code (C)

The C packing code is used for String data types. 

If specified, fields are stored using the character set specified by the Character Set property of the entity interface. If this property is set to (default), the character set is determined by $DEF_CHARSET assignment setting.

Cn can contain n bytes. Therefore, for characters in a double-byte character set, Cn can contain n/2 characters.

There are no special considerations for raw, binary, or variable-length characteristics. 

**Related Information**  

Numeric Strings (C20)

$DEF_CHARSET