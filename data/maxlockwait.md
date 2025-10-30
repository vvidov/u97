[📋 Table of Contents](../toc.md)

---

# maxlockwait

Set the period a database operation will wait for a database lock to be released.

USYS$Mnmemonic_PARAMS = maxlockwait = Seconds | -1 { | infinite}

USYS$Mnmemonic_PARAMS = mlw = Seconds | -1 { | infinite}

## Arguments

  * Secondsnumber of seconds to wait for an existing lock to be released; must be >= 0.

  * -1the application waits forever for the lock to be released. 

  * infinitethe application waits forever for the lock to be released. Use instead of -1 for MSS.

## Use

Applies to |  Mnemonic |  Connector Syntax |  Default Value if not Set  
---|---|---|---  
DB2 connector  |  DB2 |  USYS$DB2_PARAMS |  Database-level lock timeout value.   
MS SQL connector |  MSS |  USYS$MSS_PARAMS |  1  
PostgreSQL connector |  PGS |  USYS$PGS_PARAM |  1  
SAP HANA connector |  HAN |  USYS$HAN_PARAM |  1  
SQLite connector |  SLE |  USYS$SLE_PARAMS |  1  
Sybase connector |  SYB |  USYS$SYB_PARAMS |  Database-level lock timeout value.   
  
## Description

Setting maxlockwait overrides the database-level lock timeout. 

If the lock is not released after the specified number of seconds, the transaction fails with the following message: 2009 - Occurrence Locked. If maxlockwait is 0, the transaction fails immediately.

## Microsoft SQL Server and SAP HANA

If the lock timeout connector option is specified, and it is less than maxlockwait (including infinite), then lock timeout overrides maxlockwait. For more information, see [lock timeout](lock_timeout.md "Set a time-out period for transaction and query requests.").

## Example: maxlockwait

     USYS$DB2_PARAMS = isolation level:rs,  maxlockwait: 5

**Related Information**  

[lock isolation](lock_isolation.md "Set the isolation level for the database transactions of the connector.")

[lock level](lock_level.md "Set the Sybase transaction isolation level.")

[lock timeout](lock_timeout.md "Set a time-out period for transaction and query requests.")

[Locking Support on DB2](DB2U_LOCKING_CONSID.md "Full Uniface locking support \(optimistic, cautious, and paranoid\) is available.")

Locking Support on Microsoft SQL Server

Locking Support for SQLite

Locking Support on Sybase