[📋 Table of Contents](../toc.md)

---

# lock isolation

Set the isolation level for the database transactions of the connector. 

USYS$Mnemonic_PARAMS = lock isolation : Level

USYS$Mnemonic_PARAMS = iso : Level

## Arguments

Level is one of the following:

  * uncommitted read | ur

  * cursor stability | cs

  * read stability | rs

  * repeatable read | rr

  * serializable | sl

![Note icon](../images/note_icon.gif)Note: These names are defined by the SQL-92 standard. The names employed by different databases do not always correspond to these names. For example, DB2 defines repeatable read as serializable and read stability as repeatable read. Consult your database documentation for the terminology used by your database.

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector  |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace connector  |  DBE |  USYS$DBE_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
  
## Description

This option specifies the isolation level for the database transactions of the connector.

If not specified, the default is cursor stability.

**Related Information**  

[Locking Support on DB2](DB2U_LOCKING_CONSID.md "Full Uniface locking support \(optimistic, cautious, and paranoid\) is available.")

[default locking](default_locking.md "Set the default locking strategy employed by Uniface.")

update isolation