[📋 Table of Contents](../toc.md)

---

# Configuring MQL for Unicode

To configure MQL to support Unicode, edit the application assignment file.

  1. Set the unicode connector option to on: 
         
         USYS$MQL_PARAMS unicode = on

  2. Set the $WIDE_CHAR_BEHAVIOR assignment setting to BMP.

The MQL connector does not support the full Unicode range, so this setting ensures that the connector does not try to store Unicode characters outside the BMP.

  3. For a Unicode database, also set the $DEF_CHARSET setting to UTF8. 

![Caution icon](../images/caution_icon.jpg)Caution:

This setting can only be used for a Unicode database. If the database character set is not utf8, do not set $DEF_CHARSET=utf8; otherwise runtime errors can occur if Unicode characters are used.

**Related Information**  

Support for Unicode in the MQL Connector

unicode

[$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md "Specify the character set used for String fields with the W packing code.")

$DEF_CHARSET