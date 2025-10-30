[📋 Table of Contents](../toc.md)

---

# procs

Enable stored procedures. 

USYS$INF_PARAMS procs

## Description

This option enables the creation and use of stored procedures. 

If both the serial insert and procs options are enabled, the INF connector does not use the insert stored procedure for tables that contain Serial fields. 

![Note icon](../images/note_icon.gif)Note: The connector _never_ uses stored procedures to manipulate segmented fields. 

If this option is not present, stored procedures are disabled.

For more information on the use of stored procedures, refer to your Informix documentation. 

**Related Information**  

serial insert