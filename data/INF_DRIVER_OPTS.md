[📋 Table of Contents](../toc.md)

---

# Informix Connector Options

To set connector options, use the USYS$INF_PARAMS assignment setting in the [DRIVER_SETTINGS] section of the assignment file.

USYS$INF_PARAMS Option {, Optionn

## Options

  * [checking](checking.md "Specify when constraint checking should be performed.")

  * [connection](connection.md "Set the connection mechanism to be used by the INF connector.")

  * [dbms ri](dbms_ri_1.md "Allow Informix to manage referential integrity \(instead of Uniface\).")

  * [delimident](delimit.md "Delimit all database object names.")

  * [Engine Type](engine_1.md "Specify the engine type that Informix uses.")

  * [fixed point](fixed_point.md "Create decimals with no scaling as fixed point decimal \(p,0\).")

  * [hold cursors](hold_cursors.md "Prevent cursors from being closed across database commits.")

  * IsolationLevel

  * lock

  * lockmode

  * multi byte

  * nls

  * procs

  * read

  * rebuildcursor

  * serial insert

  * trim

  * wildcard literals

## Description

Most connector options enable or disable features. Some options have a numeric parameter (a non-negative decimal integer). Every numeric option has a default value, although the range of valid values is option-specific. 

## Syntax Rules

The syntax rules for USYS$INF_PARAMS are as follows: 

  * The assignment can be no longer than one line in the assignment file. 

  * Each option may be specified once. 

  * The order in which the options are specified is not significant. 

  * Multiple options must be separated by a comma. 

  * Words and numbers within each option are separated by one or more spaces or tabs. 

  * Options are not case-dependent. 

For example: 

    USYS$INF_PARAMS dbms ri, nls, procs, lockmode wait

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")