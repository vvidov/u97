[📋 Table of Contents](../toc.md)

---

# Support for Unicode in the SYB Connector

The Uniface SYB connector can support Unicode. By default, Unicode support is disabled. 

When Unicode is enabled, Unicode characters can be used in:

  * Fields with wide character packing codes (such as W10, SW* )

  * SQL Workbench and the sql Proc statement

  * Sybase stored procedures 

  * Uniface Service Stored Procedures (SSP) 

![Important icon](../images/caution_icon.jpg)Important: Unicode is not supported in table names, column names, or user names and passwords.

You can enable and configure Unicode support by setting connector options in the application assignment file. The following connector options and settings determine where Unicode characters can be used:

  * unicodeenables Unicode for fields with wide-character packing codes. By default, this is limited to characters in the Basic Multilingual Plane (BMP). 

  * [smp](SYB_smp.md "When Unicode support is enabled, allow the full range of Unicode characters to be stored in W packing code fields.")extends Unicode support to include the Supplementary Multilingual Plane (SMP) in W packing codes.

  * [charset](charset.md "Set default character set used by the Sybase open client.") utf8enables Unicode characters to be used in SQL Workbench and the sql Proc statement.

  * [keyword](SYB_keyword.md "Adds double quotes around field and table names and sets the Sybase option quoted_identifier on.")distinguishes between data and column names, so that Unicode can be used in the SQL Workbench and the sql Proc statement. 

  * [$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")=UTF8ensures that Unicode is also supported in Uniface Service Stored Procedures (SSP) and Sybase stored procedures. 

**Subtopics**

  * [Configuring SYB for Unicode](SYB_ConfiguringUnicodeSupport.md)  
To configure the Sybase connector to use Unicode, edit the application assignment file.

**Related Information**  

Uniface Support for Unicode

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")