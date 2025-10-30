[📋 Table of Contents](../toc.md)

---

# SLE Connector Options

You can assign connector options by setting USYS$SLE_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 

USYS$SLE_PARAMS Option {, Optionn}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * [create db](create_db.md "If the database file does not yet exist, creates a database file in the path specified by the connector setting.")

  * [default locking](default_locking.md "Set the default locking strategy employed by Uniface.")

  * [identifiers](identifiers.md "Enable all characters to be used in an object or field, including diacritical signs.")

  * [maxlockwait](maxlockwait.md "Set the period a database operation will wait for a database lock to be released.")

  * step size

## Description

Each assignment can be no longer than one line in the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

All options have the form Directive = Value. Instead of the equal sign (=), a colon can be used. Multiple settings can be concatenated by comma-separating options. For example: 

     [DRIVER_SETTINGS]
    USYS$SLE_PARAMS = default locking: cautious, step size = off

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")