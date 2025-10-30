[📋 Table of Contents](../toc.md)

---

# Configuring SYB for Unicode

To configure the Sybase connector to use Unicode, edit the application assignment file.

  1. To enable Unicode support in the Sybase connector:

     1. Specify the unicode connector option. 

     2. To enable storage of the entire Unicode range (or SMP) in W packing code fields, also set the smp option.

  2. To enable Unicode support in the SQL workbench, sql Proc statement, and error messages, specify the keyword and charset utf 8 options.

  3. To enable support for service stored procedures, ensure that the $DEF_CHARSET is set to UTF8.

## Example: Unicode Configuration 

     [SETTINGS]
    $DEF_CHARSET = UTF8
    
    [DRIVER_SETTINGS]
    usys$syb_params charset utf8 ,unicode, smp, keyword

**Related Information**  

Unicode

unicode

keyword

[charset](charset.md "Set default character set used by the Sybase open client.")

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")