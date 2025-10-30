[📋 Table of Contents](../toc.md)

---

# ODBC Connector Options

You can assign connector options by setting USYS$ODx_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

USYS$ODx_PARAMS Option {, Optionn}

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * [data types](data_types_ODBC.md "Specify the file containing the data type specification.")

  * [date as timestamp](date_as_timestamp.md "Map dates to timestamps")

  * [default locking](default_locking.md "Set the default locking strategy employed by Uniface.")

  * [entity names](entityNames.md "Specifies the case for table names.")

  * [field name size](field_name_size.md "Specify the maximum size of field names.")

  * [hold statements](hold_statements.md "Specify whether statements remain open after a commit.")

  * [identifiers](identifiers_1.md "Specify whether identifiers should be quoted.")

  * [identifier case](identifier_case.md "Case to use for table and column names.")

  * [identifier quote char](identifier_quote_char.md "Set the character to use as quotation mark for identifiers.")

  * [key syntax](key_syntax.md "Specify the syntax of indexes and primary keys.")

  * [logon timeout](logon_timeout_ODBC.md "Set the logon timeout.")

  * [mapping](mapping.md "Use specific data mapping of version U3.0")

  * [non null columns](non_null_columns.md "Specify whether the database supports non-null columns.")

  * open statements

  * record size

  * step size

  * [table name size](db2TableNameSize.md "Sets the maximum size of table names in the database.")

  * time as timestamp

## Description

Most connector options are enable options; a specific feature is enabled by setting the option. Some options have a numeric parameter (a nonnegative decimal integer). Each numeric option has a default value, although the range of valid values is option-specific. 

## Syntax Rules

The syntax rules for USYS$ODx_PARAMS are: 

  * Each option may be specified only once

  * Multiple options must be separated by commas (,)

  * For specifying multiple options, you can use the short format

  * Words and numbers within each option are separated by one or more spaces or tabs

  * Options are not case-dependent

  * All options have the form Directive = Value. Instead of the equal sign (=), a colon can be used. For example: 
        
        USYS$OD0_PARAMS = step : 20, default locking = O

## ODBCCONF Settings and ODBC Options

The previous ODBC Connector had a configuration tool called ODBCCONF, which has been replaced by new configuration utilities uodbccfg.exe (for version U4.0) and uodbccfg41.exe (for version U4.1). The following tables show the old ODBCCONF settings and their equivalent ODBC options in the Uniface ODBC Connector.

Table 1. ODBCCONF Settings Mapped to ODBC OptionsODBCCONF Setting | ODBCCONF Value | ODBC Option Name | ODBC Option Value  
---|---|---|---  
Index type | Datasource (default) Paradox tables Foxpro tables DOS file system | key syntax | index (default) paradox foxpro dosfile  
Primary key clause | None Constraint Primary key | key syntax | See Index type constraint primary key  
Table / Column case | Uppercase / Lowercase | identifier case | upper (default) / lower  
Map dates to timestamps |  | date as timestamp | on (default) / off  
Map times to timestamps |  | time as timestamp | on (default) / off  
Limits of open tables | Number | open statements | Number  
  
Table 2. Implicit ODBCCONF Settings Mapped to ODBC optionsODBCCONF Setting | ODBCCONF Value | ODBC Option Name | ODBC Option Value  
---|---|---|---  
Identifier quote character |  | identifier quote char | Commonly " (double quote) or ' (single quote)  
|  | table name size | Maximum size of table name  
|  | field name size | Maximum size of field name  
|  | non-null columns | on or off  
|  | record size | Maximum size of record (row)  
|  | identifiers | quoted or unquoted  
  
Table 3. Obsolete ODBCCONF SettingsODBCCONF Setting | ODBCCONF Value  
---|---  
Commit on create table |    
Character dates as YYMMDD | On / Off  
Date base date |    
  
**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")