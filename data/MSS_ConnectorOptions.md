[📋 Table of Contents](../toc.md)

---

# MSS Connector Options

You can assign connector options by setting USYS$MSS_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

USYS$MSS_PARAMS Option {, Option1}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")
  * [connection pooling](connection_pooling.md "Determines whether connection pooling is enabled.")
  * [connections](connections.md "Set the number of concurrent connections the connector is allowed to maintain.")
  * [dbowner](dbowner.md "Specify that called stored procedures should be prefixed with the owner name.")
  * [entity names](entityNames.md "Specifies the case for table names.")
  * [hold statements](hold_statements.md "Specify whether statements remain open after a commit.")
  * [identifiers](identifiers.md "Enable all characters to be used in an object or field, including diacritical signs.")
  * [keysetcursor](keysetcursor.md "Set the cursor type to SQL_CURSOR_KEYSET_DRIVEN to improve performance when using the order by clause on large tables.")
  * [lock granularity](lock_granularity.md "Set the amount of data actually locked out for other users when issuing a lock.")
  * [lock isolation](lock_isolation_1.md "Set the isolation level for the database transactions of the connector.")
  * [logon timeout](logon_timeout_1.md "Set the number of seconds to wait for a successful logon before yielding.")
  * [mapping](mapping_3.md "Specify how data types are to be mapped.")
  * [maxlockwait](maxlockwait.md "Set the period a database operation will wait for a database lock to be released.")
  * multiple active result sets
  * nls
  * open statements
  * pra
  * procedures
  * record size
  * ri
  * segmented fields
  * slctenhance
  * sql92npw
  * step size
  * stmtcache
  * updblobspr
  * upgrade fetch procedures

## Description

Most connector options enable or disable features. Some options have a numeric parameter (a non negative decimal integer). Every numeric option has a default value, although the range of valid values is option-specific. 

## Syntax Rules

The syntax rules for USYS$MSS_PARAMS are: 

  * All options have the form Directive = Value. Instead of the equals sign (=), a colon (:) can be used. 

  * The total length of the assignment should not exceed 80 characters. Use the short format shown in the example for multiple options.

  * Each option must be specified only once 

  * Multiple options must be separated by commas (,) 

  * Words and numbers within each option are separated by one or more spaces or tabs 

  * Options are not case-dependent 

Example long format for two options: 

     USYS$MSS_PARAMS = isolation=read uncommitted, entity names=upper

Example short format for four options: 

     USYS$MSS_PARAMS = iso:ru, ents:upper, procs:off, mapping=2

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")