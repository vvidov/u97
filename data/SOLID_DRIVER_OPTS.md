[📋 Table of Contents](../toc.md)

---

# SOL Connector Options

You can assign connector options by setting USYS$SOL_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 

USYS$SOL_PARAMS Option {, Optionn}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * [hold statements](hold_statements.md "Specify whether statements remain open after a commit.")

  * [logon timeout](logon_timeout.md "Set the logon timeout.")

  * [mapping](mapping_1.md "Specify how data types are to be mapped.")

  * [nls](nls_1.md "Enable multibyte character sets.")

  * [open statements](open_statements.md "Specify the number of statements held open by the connector.")

  * [smp](smp.md "Include the entire Unicode range \(SMP\) to enable storage of the entire Unicode range \(or SMP\) in W packing code fields..")

  * step size

## Description

Each assignment can be no longer than one line in the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

All options have the form Directive = Value. Instead of the equal sign (=), a colon can be used. Multiple settings can be concatenated by comma-separating options. For example: 

    [DRIVER_SETTINGS]
    USYS$SOL_PARAMS = logon timeout: 5, open: 30
    USYS$SOL_PARAMS = step size = 20, nls = on

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")