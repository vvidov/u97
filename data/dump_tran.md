[📋 Table of Contents](../toc.md)

---

# dump tran

Generate dump transaction statements in the SQL scripts created by the Create Table utility. 

USYS$SYB_PARAMS = dump tran {DatabaseName}

## Arguments

DatabaseNamename of the database which should have its transaction log truncated.

## Description

When this option is enabled, one dump transaction command is added for each table in the Create Table utility script: 

dump transaction DatabaseName with truncate_only