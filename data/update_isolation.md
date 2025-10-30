[📋 Table of Contents](../toc.md)

---

# update isolation

Specify an isolation level to be used specifically by the lock Proc statement.

USYS$Mnemonic_PARAMS = update isolation : Level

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

Applies to | Mnemonic | Connector Syntax  
---|---|---  
DB2 connector version U3.x | DB2 | USYS$DB2_PARAMS  
DB2 Everyplace connector  | DBE | USYS$DBE_PARAMS  
  
## Description

Use this setting when the lock isolation connector option is set to uncommitted read  or cursor stability, which are levels that do little locking.

Set update isolation level to read stability or repeatable read to have the lock Proc statement lock all modified records.

![Note icon](../images/note_icon.gif)Note: Although the update isolation option accepts and applies all isolation levels, only repeatable read or read stability will have any effect.

When no update isolation level is specified, read stabilty is the default. This causes all records that you modify to get locked by default when cautious locking is in effect.

To prevent other Uniface processes that are waiting for a lock to be released from waiting indefinitely, use the maxlockwait setting to define a timeout value. When that time has expired, the user will receive an error message and can then continue.

**Related Information**  

[Locking Support on DB2](DB2U_LOCKING_CONSID.md "Full Uniface locking support \(optimistic, cautious, and paranoid\) is available.")

[Locking Strategies](Locking_strategies.md "Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined.")

[lock isolation](lock_isolation.md "Set the isolation level for the database transactions of the connector.")