[📋 Table of Contents](../toc.md)

---

# identifiers

Enable all characters to be used in an object or field, including diacritical signs.

USYS$Mnemonic_PARAMS = identifiers : quoted | unquoted

USYS$Mnemonic_PARAMS = ids:quoted | unquoted

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector  |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace connector  |  DBE |  USYS$DBE_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
MySQL connector |  MQL |  USYS$MQL_PARAMS  
PostgreSQL connector |  PGS |  USYS$PGS_PARAMS  
SQLite connector |  SLE |  USYS$SLE_PARAMS  
  
## Description

This option controls whether identifiers such as table names or field names in generated SQL statements will be enclosed in double quotation marks. This is useful when reserved words are used as entity or field names. 

When this option is set to quoted, all characters can be used in an object or field, including diacritical signs.

If this setting is not specified, it defaults to unquoted.

![Note icon](../images/note_icon.gif)Note: Uniface configures its default SQLite Repository database to use identifiers: quoted.