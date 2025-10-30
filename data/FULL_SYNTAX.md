[📋 Table of Contents](../toc.md)

---

# $FULL_SYNTAX

Specify the allowed character set for the field syntax definition, when the full character range is specified (FUL shorthand code).

$FULL_SYNTAX{=} unicode | v8 | bmp | latin-1 | ascii

## Arguments

  * unicodefull range of Unicode character set. This is the default value.

  * v8full range of Unicode character set plus Uniface meta characters missing in Unicode. See Unicode Compatibility Issues.

  * bmpUnicode BMP characters. See Unicode.

  * latin-1ISO 8859-1 character set for Western European languages.

  * asciiASCII characters.

## Defaults

Assignment file: | client assignment files, usys.asn, idf.asn  
---|---  
Section: | [SETTINGS]  
Default value: | unicode  
  
**Related Information**  

Field Syntax