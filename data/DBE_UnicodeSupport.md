[📋 Table of Contents](../toc.md)

---

# Support for Unicode in DBE Connector

DB2 Everyplace is Unicode enabled, but to use Unicode on mobile devices you usually need to install additional Unicode fonts and configure Uniface to use them.

On a standard mobile device for the US or Western Europe, there are only three fonts installed, which are stripped-down versions of the desktop fonts with the same name. To display characters from other languages such as Japanese:

  1. Install additional fonts that contain the characters. 

  2. Add the fonts under the screen registry sub-key where the Uniface initialization settings are stored. For more information, see [[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.").

## Restrictions

All SQL statements are in UTF-8. However, because DB2 Everyplace works in a byte-oriented way and does not do any code page conversion or character checking, the SQL wildcard character (_) matches one byte, rather than one character. As a result, retrieve profiles with GOLD ?, will only match ASCII characters, which can be represented in UTF-8 with just one byte. To match characters that occupy more than one byte in UTF-8, such as Hebrew, Arabic, and Japanese characters, you need to specify two or three GOLD ? characters in the retrieve profile. 

![Note icon](../images/note_icon.gif)Note: This is a limitation of DB2 Everyplace that may be lifted in a future version of the database, so you should not rely on this behavior in your Uniface programs.