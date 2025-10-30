[📋 Table of Contents](../toc.md)

---

# Working with Database-Generated Values  in SAP HANA

SAP HANA makes a distinction between generated values and default values.

  * Generated values are only possible on column tables, which Uniface does not support. 

  * Default values are possible on row tables, so could be encountered by Uniface. 

![Note icon](../images/note_icon.gif)Note: Using default values can lead to problems when optimistic locking is used and no U_VERSION column is present. 

**Related Information**  

U_VERSION for Improving Locking Performance