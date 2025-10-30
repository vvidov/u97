[📋 Table of Contents](../toc.md)

---

# upgrade integrity

Use to upgrade from U2. x connectors. 

USYS$RDB_PARAMS = upgrade integrity

## Description

Use the upgrade integrity connector option when performing an upgrade from U2.x connectors. To update the application model, generate a Rdb SQL script file using the Drop referential integrity constraints in DBMS script from the Create Script form.This script will drop all the existing constraints that may have been created by the U2.x connectors. 

**Related Information**  

[enable referential integrity](enable_referential_integrity.md "Check for referential integrity violations.")

[disable referential integrity](disable_referential_integrity.md "Disable referential integrity checks in RDB.")