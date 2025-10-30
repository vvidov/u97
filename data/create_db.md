[📋 Table of Contents](../toc.md)

---

# create db

If the database file does not yet exist, creates a database file in the path specified by the connector setting.

USYS$Mnmemonic_PARAMS create db=on | off

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
EDB Embedded Database |  EDB |  USYS$EDB_PARAMS  
Microsoft SQL Server Mobile connector |  MSM |  USYS$MSM_PARAMS  
SQLite connector |  SLE |  USYS$SLE_PARAMS  
  
## Description

If this option is omitted, the default value is off.

## EDB

This option creates the volume named in the EDB: path, if it does not exist yet. If a password is specified in the EDB: path, then this password is set for the new volume. Any program accessing the new volume must provide the same password. 

## MSM

This option creates the .sdf file named in the MSM: path, if the file does not exist yet. If a password is also specified, the created database file will be password-protected with that password. Any program accessing the new database file must provide the same password. 

## SLE

Uniface configures its default SQLite Repository database to use create db: on. 

**Related Information**  

Database Access on EDB

Database Access on MSM

Database Access on SQLite