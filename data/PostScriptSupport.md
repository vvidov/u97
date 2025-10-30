[📋 Table of Contents](../toc.md)

---

# PostScript Support

Uniface supports output to PostScript files. PostScript files can be directed to a third-party utility for printing or conversion to PDF. This is useful for batch PDF generation, but also provides enhanced printing capabilities on non-Windows platforms.

The P_X11 device translation table enables PostScript output. (There is also a P_POSTSCRIPT translation table, but it only provides text output, with no support for graphics.) As with all device translation tables, you can copy and edit it to meet your needs, for example, by defining your own device modes to control page size and orientation. For more information, see [Device Translation Tables for Printing](Enhanced_printing_device_translation_tables_IS.md "Printer device tables are a collection of sequences \(control codes\) associated with specific logical functions \(such as bold, form feed, and init\). The sequences begin with the escape character and are referred to as escape sequences.").

It is possible to configure the fonts used for PostScript printing. On Unix, edit the [FONTS] section of the psdef.txt file. On Windows, add a [postscript] section to your initialization file (usys.ini). 

It is not possible to print Unicode to PostScript. Only selected European special characters are supported. 

**Subtopics**

  * Printing to PostScript  
To print to PostScript, you need to define a print job model that uses the P_X11 translation table.
  * [Font Support for PostScript Output](FontSupport_for_Postscript.md)  
Font rendering for PostScript depends on the font files on your machine. Only Adobe PostScript Type 1 fonts are supported for PostScript printing.
  * [Page Sizes for PostScript](PostScriptPageSizes.md)  
Uniface supports standard US and ISO paper sizes for PostScript printing.
  * [European Special Characters for Postscript](PostscriptSpecialCharacters.md)  
The Uniface PostScript driver supports a limited set of special characters. It does not support Unicode.
  * [Differences Between P_MSWINX and P_X11 Output](DifferencesBetweenWinAndPostscriptPrinting.md)  
For enhanced printing, Uniface provides the P_MSWINX device translation table for Windows and the P_X11 table for PostScript. However, there are differences in print output produced, especially in the way colors and images are handled.

**Related Information**  

psdef.txt

[[postscript]](_POSTSCRIPT_C95B4ABB5AA55977655E749451055DE9.html "The \[postscript\] section defines logical fonts that override those used by default when printing to PostScript on Windows.")