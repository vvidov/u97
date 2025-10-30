[📋 Table of Contents](../toc.md)

---

# Support for Unicode in the MQL Connector

The Uniface MQL connector can support Unicode. By default, Unicode support is disabled. 

MySQL versions 5.0 and 5.1 provide Unicode support through the utf8 and the ucs2 character sets, which support the Unicode Basic Multilingual Plane (BMP). MySQL 5.5 provides a full range of Unicode character setsutf32, utf16, ucs2, utf8mb4, and utf8. For more details about MySQL Unicode support, consult the MySQL documentation. 

The MQL connector provides Unicode support for the MySQL utf8 character set, which only supports the Unicode Basic Multilingual Plane (BMP). 

You can enable Unicode support by:

  * Setting the connector option unicode=onenables fields with wide-character packing codes (such as W10, SW* ) to be mapped to the utf8 character set. For more information, see unicode.

  * Setting $DEF_CHARSET=UTF8enables Unicode characters to be used in table names and column names, user names and passwords, the SQL Workbench and the sql Proc statement. It also sets the default character set for communicating with the MySQL Server to utf8. 

![Note icon](../images/note_icon.gif)Note: Set $DEF_CHARSET=UTF8 only if the default character set of the MySQL database is utf8. 

**Subtopics**

  * [Configuring MQL for Unicode](ConfiguringMQLforUnicode.md)  
To configure MQL to support Unicode, edit the application assignment file.

**Related Information**  

Uniface Support for Unicode

unicode

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")