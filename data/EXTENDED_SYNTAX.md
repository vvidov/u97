[📋 Table of Contents](../toc.md)

---

# $EXTENDED_SYNTAX

Specify which characters are allowed as extended characters (~& or ~@) in the field syntax definition.

$EXTENDED_SYNTAX{=} unicode | v8 | bmp | latin-1 | ascii

## Arguments

  * unicodefull range of Unicode character set. This is the default value.

  * v8full range of Unicode character set plus Uniface meta characters missing in Unicode. See Unicode Compatibility Issues.

  * bmpUnicode BMP characters. See Unicode.

  * latin-1ISO 8859-1 character set for Western European languages.

  * asciiASCII characters.

**Related Information**  

Field Syntax