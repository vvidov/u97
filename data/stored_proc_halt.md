[📋 Table of Contents](../toc.md)

---

# stored proc halt

Enable stored procedures. 

USYS$RDB_PARAMS = stored proc halt

USYS$RDB_PARAMS = H

## Description

Stored procedures are enabled by specifying the appropriate option (J or H), in the assignment file. Default stored procedures enabling is off. 

In order to let the connector call stored procedures, the modules which contain the procedures have to be created using the Create Table utility. 

**Related Information**  

stored proc nohalt