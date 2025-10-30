[📋 Table of Contents](../toc.md)

---

# default locking

Set the default locking strategy employed by Uniface.

USYS$Mnemonic_PARAMS = default locking : optimistic | cautious

USYS$Mnemonic_PARAMS = locktype : o | c

## Description

This option sets the default locking strategy employed by Uniface. If not specified, the default is optimistic.

If you set the default locking to cautious, it can be overridden for individual entities by specifying optimistic locking in the entity definition. 

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
DB2 connector  |  DB2 |  USYS$DB2_PARAMS  
DB2 Everyplace connector  |  DBE |  USYS$DBE_PARAMS  
Oracle Lite connector  |  ORL |  USYS$ORL_PARAMS  
ODBC connector |  ODx |  USYS$ODx_PARAMS  
SQLite |  SLE |  USYS$SLE_PARAMS  

**Related Information**  

Locking Strategies

[Locking Support on DB2](DB2U_LOCKING_CONSID.md "Full Uniface locking support \(optimistic, cautious, and paranoid\) is available.")

lock isolation

update isolation