[📋 Table of Contents](../toc.md)

---

# More Properties (Field Interface)

Define field interface definitions for subfields, variable length fields, and database I/O translation. 

Normally, you do not need to consider these properties. They are intended only for existing databases which support these features. 

## Fields

  * [Fixed Length of Subfield](FIXED_LENGTH_OF_SUBFIELD.md "The length of fixed-length subfields.")

  * [Subfield Separator](SUBFIELD_SEPARATOR.md "Character to be used as the subfield separator in the display; the default is GOLD ; \(semicolon\).")

  * [Identification Type](ID_TYPE_FIELD_INT.md "The method used to identify the beginning of a subfield.")

  * [Field Identifier](FIELD_IDENTIFIER.md "The ASCII string that marks a variable-length field. For nonprinting ASCII, use the decimal value \(for example, ^28\).")

  * [First Subfield Identifier](FIRST_SUBFIELD_ID.md "The string identifier that marks the first subfield for variable-length string identification. To use a nonprinting ASCII character, enter the decimal value of the ASCII string \(for example, ^29\).")

  * [Database I/O Translation](DATABASE_IO_TRANSLATION.md "Indicates whether data strings should be translated on database input and output.")

## How to

Using subfields is not recommended. Define subfields only when accessing existing databases that contain subfields. 

For variable length techniques, see Variable-Length Fields