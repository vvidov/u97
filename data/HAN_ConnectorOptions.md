[📋 Table of Contents](../toc.md)

---

# HAN Connector Options 

You can assign connector options by setting USYS$HAN_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

USYS$HAN_PARAMS Option { , Option 1 }

## Options

  * [connection pooling](connection_pooling.md "Determines whether connection pooling is enabled.")
  * [connections](connections.md "Set the number of concurrent connections the connector is allowed to maintain.")
  * [entity names](entityNames.md "Specifies the case for table names.")
  * identifier case
  * lock isolation
  * lock timeout
  * logon timeout
  * maxlockwait
  * nls
  * open statements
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

     USYS$HAN_PARAMS = lock isolation=read uncommitted, entity names=upper

Short format

     USYS$HAN_PARAMS = iso:ru, ents:upper