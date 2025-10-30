[📋 Table of Contents](../toc.md)

---

# Support for Unicode in SLE Connector

The Uniface SLE connector supports the full Unicode range.

You can enable Unicode support by: 

  * Using wide-character packing codes (such as W20). W packing codes are stored as UTF-8 and support the full Unicode range.

  * Setting $DEF_CHARSET=UTF8. This also enables Unicode characters to be used in the SQL Workbench and the sql Proc statement.

For or more information, consult the SQLite documentation. 

**Related Information**  

Uniface Support for Unicode

[$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.")