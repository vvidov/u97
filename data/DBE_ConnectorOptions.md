[📋 Table of Contents](../toc.md)

---

# DBE Connector Options

You can assign connector options by setting USYS$DBE_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

USYS$DBE_PARAMS Option {, Optionn}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * default locking

  * identifiers

  * lock isolation

  * nulldefault

  * open statements

  * ri

  * step size

  * [unicode](dbeUnidoc.md "Enable or disable the W packing code.")

  * update isolation

## Description

The syntax rules for USYS$DBE_PARAMS are as follows: 

  * Each assignment can be no longer than one line in the assignment file. 

  * Each option may be specified only once. 

  * Multiple options must be separated by a comma. 

  * Parameter names and their values must be separated by a colon (:)

  * The order in which the options are specified is not significant. 

  * When a parameter name consists of more than one word, such as open statements, these words should be separated by exactly one space. Before or after the colon, an arbitrary number of spaces is allowed. For example: 

USYS$DBE_PARAMS = open statements : on

  * Options are not case-dependent. 

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")