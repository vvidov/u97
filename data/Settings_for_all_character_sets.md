[📋 Table of Contents](../toc.md)

---

# Settings for All Character Sets

The .ini and .asn settings are used for all character sets.

Table 1. Settings in .ini file [NLS](NLS.md "Specifies the character set supported by the current Uniface installation.") |  Specify the character set that is supported by the current Uniface installation.  
---|---  
[Profile](PROFILE.md "Determines the prefix character used when displaying profile characters in widgets \(but not Unifields\).") |  Specify the display profile characters.  
[[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.") |  Some GUI settings are dependent on the character set. For example, a Simplified Chinese Uniface version, has setting HyperLabel=Arial,Simplified Chinese,8,underline.  
  
Uniface is character set independent. It's internal character set is UTF-8, but it can be run in any Uniface supported character sets environment. Such independence is achieved by means of translation tables. A translation table defines a mapping between the Uniface internal character set and a Uniface supported character set. For example, the Euro sign is coded as x20AC (Unicode) in Uniface internally, and as x80 in character set CP1252. In the Uniface translation table CP1252, there is an entry that maps x20AC to x80 and vice versa. When Uniface writes into a file that is stored as CP1252 code, Uniface sends code x80 to the file. 

Table 2. Translation Tables in Assignment File $SYS_CHARSET |  Specify a character set used to communicate with the operating system.  
---|---  
[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.") |  Specify a character set used to communicate with the database.  
[$KEYBOARD](KEYBOARD.md "Specify a translation table for input characters.") |  Specify a translation table used for entering characters.  
[$DISPLAY](DISPLAY.md "Specify a translation table for display in character-based user interface \(CHUI\).") |  Specify a translation table used for displaying characters.  
  
## $LANGUAGE

Uniface installation program initializes the $LANGUAGE with the language abbreviation of the installed character set in the usys.asn file. For example, if you selected Japanese during the installation, $LANGUAGE = JPN. However, you can change this setting according to the library and global objects used in your application. For more information, see [$LANGUAGE](LANGUAGE.md "Assign the language for global objects.").

You can define multiple language versions of global objects in a library. $LANGUAGE is used together with $VARIATION to determine which language version of the global objects are used in your application.For more information, see [Defining Libraries and Global Objects](defingingLibrariesAndGlobalObjects_Intro.md "Libraries are collections of objects that can be reused by other application components. Libraries can include language definitions, counters, and global objects such as menus and tool bars, messages, global variables and constants, images, and so on.") and $VARIATION.

## [META_LANGUAGE]

In earlier Uniface versions, its internal character set was the meta character set. From version 9, Unicode becomes its internal character set. For the compatibility reason, the meta character set is still used. These result in some problems. This assignment section is used to define your own character mapping to solve the problems. For more information, see [Unicode Compatibility Issues](Limitations_and_Solutions.md "Earlier versions of Uniface used the Uniface meta character set as its internal character set. Uniface 9 uses Unicode as its internal character set. For compatibility reasons, the meta character set is still used, but this results in some problems. Assignment settings are available to solve these issues.").

## DEFAULTENCODING

For a web application, the browser should be able to display the specific language. Make sure that the browser's Encoding view is switched to the correct language. To do so, set the DEFAULTENCODING parameter. For more information, see [DEFAULTENCODING](DEFAULTENCODING.md "Specifies the default encoding used for converting inbound and outbound HTML.").