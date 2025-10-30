[📋 Table of Contents](../toc.md)

---

# Oracle Connector Options

To set connector options, use the USYS$ORA_PARAMS assignment setting in the [DRIVER_SETTINGS] section of the assignment file. 

USYS$ORA_PARAMS Option {, Optionn}

## Options

  * [array fetch size](array_fetch_size.md "Set minimum size of array when using Oracle array fetching.")

  * [disable cache](disable_cache.md "Keeps only the most recent statement in cache.")

  * [disable all checks](disable_all_checks.md "Skip all table existence checks.")

  * [disable checks](disable_checks.md "Skip the run-time consistency checks for storage formats when the table is opened, and for the major or minor version when packages are used.")

  * [disable escape](disable_escape.md "Do not use ESCAPE clause with LIKE operator.")

  * [disable foreign key rules](disable_foreign_key_rules.md "Disable the Uniface implementation of the CAS and NULL foreign key rules on delete of a row in a one table.")

  * [disable hint first_rows](disable_hint_first_rows.md "Do not generate the optimizer hint FIRST_ROWS.")

  * [disable lws close](Disable_lws_close.md "Keep the master connection open after ending a lightweight session")

  * [disable packages](disable_packages.md "Do not generate or use stored packages.")

  * [disable precompiler connect](disable_precompiler_connect.md "Use OCI instead of precompiler interface for first logon path.")

  * [disable rowid](disable_rowid.md "Disable the use of Rowids.")

  * [enhanced numbers](enhanced_numbers.md "Use an enhanced Oracle number mapping.")

  * [fetch_lob_as_long](fetch_lob_as_long.md "Fetches data in a CLOB segmented field in the same manner as LONG.")

  * [fixed array size](fixed_array_size.md "Use exact array size specified by array fetch size. Do not increase array size for small records.")

  * [ignore missing packages](ignore_missing_packages.md "Use dynamic SQL when package is missing.")

  * [map fixed length to variable](map_fixed_length_to_variable.md "Map all character strings to Varchar2. Do not use Char.")

  * [multi byte](multi_byte.md "Enable Oracle for multibyte character sets.")

  * [nulls last](nulls_last.md "Request 'nulls last' when using read order by statements.")

  * [open cursors](open_cursors_1.md "Set maximum number of cursors per logon path which may be explicitly opened.")

  * step size

  * support obsolete 3gl services

  * unicode smp

  * upgrade packages

  * use_timestamp

  * uselike

  * [nclob_ext](nclob_ext.md "Store NCLOB data in the Unicode format.")

  * u2 default mapping

  * u2 enhanced_mapping

  * u2 enhanced_mapping_2

  * u36_compatibility

  * u4_compatibility

## Description

Most connector options enable or disable a specific feature by setting the option. Some options have a numeric parameter which must be a non-negative decimal integer. The range of valid values is option-specific. Every numeric option has a default value. 

Every connector option can be specified using either a Long format, which is readable, or a short format, which allows you to set many options in the USYS$ORA_PARAMS assignment. 

If the Uniface Application Server is used, the USYS$ORA_PARAMS assignment setting must be in an assignment file on the server platform. The setting must be in an assignment file on the client platform if Oracle is accessed locally or if SQL*Net is used. 

    USYS$ORA_PARAMS = disable packages, oc 100, af 12
    USYS$ORA_PARAMS = step size 20, array fetch size 20, fixed array size
    USYS$ORA_PARAMS = dhfr, fa, oc 100, de, im

## Syntax Rules

The syntax rules for USYS$ORA_PARAMS are as follows: 

  * The assignment can be no longer than one line in the assignment file. 

  * All connector options have the form Directive = Value. Instead of the equal sign (=), a colon can be used. 

  * Each option may be specified once, either in Long format or in short format, not both. Options in Long format may be mixed with other options in short format. 

  * The order in which the options are specified is not significant. 

  * Multiple options must be separated by a comma. 

  * Words and numbers within one option are separated by one or more spaces and tabs. 

  * Options are not case-dependent. 

## Limitations on Oracle Connector Options

Limitations on combining connector options include the following: 

  * The following combinations of options are not valid: 

    * disable packages and ignore missing packages

    * disable packages and upgrade packages

    * disable checks and ignore missing packages

  * The following connector errors can be generated because of incorrect assignments to USYS$ORA_PARAMS: 

    * Oracle connector Error [-7]: Value out of range: Value

    * Oracle connector Error [-8]:

Syntax error or illegal value in USYS$ORA_PARAMS assignment

    * Oracle connector Error [-9]: Invalid combination 

of connector options in USYS$ORA_PARAMS assignment

  * Some examples of correct USYS$ORA_PARAMS assignments are as follows: 

    * USYS$ORA_PARAMS = disable packages, oc 100, af 12

    * USYS$ORA_PARAMS = step size 20, array fetch size 20,

fixed array size

    * USYS$ORA_PARAMS = dhfr, fa, oc 100, de, im, dsf

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")

[Tuning Tips for Oracle Databases](OracleIS.md "Oracle database can be tuned to improve performance with a Uniface application.")