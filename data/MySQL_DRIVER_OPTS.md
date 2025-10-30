[📋 Table of Contents](../toc.md)

---

# MySQL Connector Options

You can assign connector options by setting USYS$MQL_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 

USYS$MQL_PARAMS Options {, Optionsn}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * [engine](engine.md "Specify the storage engine to use.")

  * [entity names](entityNames.md "Specifies the case for table names.")

  * [hold statements](hold_statements.md "Specify whether statements remain open after a commit.")

  * [identifiers](identifiers.md "Enable all characters to be used in an object or field, including diacritical signs.")

  * [lock isolation](lock_isolation_2.md "Set the isolation level of transactions.")

  * [logon timeout](logon_timeout.md "Set the logon timeout.")

  * mapping

  * open statements

  * segmented fields

  * step size

  * unicode

## Description

All options have the form Directive = Value. Instead of the equal sign (=), a colon can be used. You can concatenate multiple settings by separating the options with commas, and you can use option abbreviations, if available. For example: 

     USYS$MQL_PARAMS = open: 30, step size = 20, hs = on

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")