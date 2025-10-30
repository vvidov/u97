[📋 Table of Contents](../toc.md)

---

# stored proc nohalt

Enable stored procedures or use dynamic SQL when needed. 

USYS$RDB_PARAMS = stored proc nohalt

USYS$RDB_PARAMS = J

## Description

Stored procedures are enabled by specifying the appropriate option in the assignment file (J or H). By default stored procedures enabling is off. 

In order to let the connector call stored procedures, the modules which contain the procedures have to be created using the Create Table utility. 

**Related Information**  

[stored proc halt](stored_proc_halt.md "Enable stored procedures.")