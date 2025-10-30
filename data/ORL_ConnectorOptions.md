[📋 Table of Contents](../toc.md)

---

# Oracle Lite Connector Options

You can assign connector options by setting USYS$ORL_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

USYS$ORL_PARAMS {=} Option{, Optionn}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * [default locking](default_locking.md "Set the default locking strategy employed by Uniface.")

  * [hold statements](hold_statements.md "Specify whether statements remain open after a commit.")

  * [identifiers](identifiers.md "Enable all characters to be used in an object or field, including diacritical signs.")

  * [lock isolation](lock_isolation_1.md "Set the isolation level for the database transactions of the connector.")

  * [nulldefault](nulldefault.md "Replace NULL values with default values.")

  * [open statements](open_statements.md "Specify the number of statements held open by the connector.")

  * ri

  * step size

## Description

The syntax rules for setting USYS$ORL_PARAMS are as follows:

  * Each assignment can be no longer than one line in the assignment file. 

  * Each option may be specified only once. 

  * Multiple options must be separated by a comma. 

  * Option names and their values must be separated by a colon (:)

  * The order in which the options are specified is not significant. 

  * Options are not case-dependent. 

  * If an option name consists of more than one word, such as hold statements, these words should be separated by exactly one space. Before or after the colon, an arbitrary number of spaces is allowed. For example: 

USYS$DB2_PARAMS = hold statements : on