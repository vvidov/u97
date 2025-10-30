[📋 Table of Contents](../toc.md)

---

# PGS Connector Options

You can assign connector options by setting USYS$PGS_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

USYS$PGS_PARAMS Option {, Option1}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")
  * [connection pooling](connection_pooling.md "Determines whether connection pooling is enabled.")
  * [connections](connections.md "Set the number of concurrent connections the connector is allowed to maintain.")
  * [entity names](entityNames.md "Specifies the case for table names.")
  * [hold statements](hold_statements.md "Specify whether statements remain open after a commit.")
  * [identifiers](identifiers.md "Enable all characters to be used in an object or field, including diacritical signs.")
  * [keysetcursor](keysetcursor.md "Set the cursor type to SQL_CURSOR_KEYSET_DRIVEN to improve performance when using the order by clause on large tables.")
  * [lock isolation](lock_isolation_1.md "Set the isolation level for the database transactions of the connector.")
  * [logon timeout](logon_timeout_1.md "Set the number of seconds to wait for a successful logon before yielding.")
  * [maxlockwait](maxlockwait.md "Set the period a database operation will wait for a database lock to be released.")
  * [open statements](open_statements.md "Specify the number of statements held open by the connector.")
  * procedures
  * ri
  * segmented fields
  * smp
  * step size
  * stmtcache

## Description

Most connector options enable or disable features. Some options have a numeric parameter (a non negative decimal integer). Every numeric option has a default value, although the range of valid values is option-specific. 

## Syntax Rules

The syntax rules for setting connector options are: 

  * Options can be set using either a colon (:) or an equals sign (=). Thus Option:Value is the same as Option=Value. 

For example: ri:on and ri=on. 

  * The total length of the assignment should not exceed 80 characters. Use the short format shown in the example for multiple options.

  * Each option must be specified only once 

  * Multiple options must be separated by commas (,) 

  * Words and numbers within each option are separated by one or more spaces or tabs 

  * Options are not case-dependent 

Long format 

     USYS$PGS_PARAMS = isolation=read uncommitted, entity names=upper

Short format

     USYS$PGS_PARAMS = iso:ru, ents:upper