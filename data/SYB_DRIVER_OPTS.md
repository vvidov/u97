[📋 Table of Contents](../toc.md)

---

# SYB Connector Options

You can assign connector options by setting USYS$SYB_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 

USYS$SYB_PARAMS Option {, Optionn}

## Options

  * [allpages locking](all_pages_locks.md "Create tables with all pages locking.")
  * [convert numeric](convert_numeric.md "Enables data to be correctly retrieved when the length of a numeric database field is longer than the length defined in the Uniface field interface definition.")
  * [charset](charset.md "Set default character set used by the Sybase open client.")
  * [datapages locking](data_pages_locks.md "Create tables with data pages locking.")
  * [dbms ri](dbms_ri.md "Enable Sybase referential integrity controls.")
  * [delay textptr check](delay_textptr_check.md "Disable textpointer check during Fetch requests.")
  * [disable lower](disable_lower.md "Access table and field names when they are in uppercase.")
  * [disable numerics](Disable_numerics.md "Disable support for numeric and identity data types.")
  * [disable procs](disable_procs.md "Disable the use of all stored procedures.")
  * [disable proc check](disable_proc_check.md "Disable the Sybase connector check for stored procedures.")
  * [dump tran](dump_tran.md "Generate dump transaction statements in the SQL scripts created by the Create Table utility.")
  * [identity insert](identity_insert.md "Control the actual value inserted into a Sybase identity field.")
  * keyword
  * [language](language_1.md "Specify the language used by the Sybase SQL Server for error messages.")
  * [lock level](lock_level.md "Set the Sybase transaction isolation level.")
  * [maxlockwait](maxlockwait.md "Set the period a database operation will wait for a database lock to be released.")
  * [multi byte](multi_byte_1.md "Enable multibyte character sets.")
  * [row level locks](row_level_locks.md "Create tables with row level locking.")
  * [row limit](row_limit.md "Set the limit for the number of bytes in the fixed-length portion of a record.")
  * [step size](step_size_1.md "Set the size of each step in the Uniface stepped hitlist.")
  * [strip spaces](strip_spaces.md "Strip trailing spaces off char field values returned by the sql Proc statement.")
  * tds_packetsize
  * U2 transaction
  * U4 upgrade
  * unicode
  * upgrade locks
  * upgrade procs
  * widetable overflow

## Description

Most connector options enable or disable a specific feature by setting the option. Some options have a numeric parameter. This parameter must be a non-negative decimal integer (every numeric option has a default value). The range of valid values is option-specific. 

Every connector option can be specified using either a long format, which is readable, or a short format, which allows you to set many options in the USYS$SYB_PARAMS assignment. 

## Syntax Rules

The syntax rules for USYS$SYB_PARAMS are as follows: 

  * The assignment can be no longer than one line in the assignment file. 

  * Each option may be specified once, either in long format or in short format, not both. Options in long format may be mixed with other options in short format. 

  * The order in which the options are specified is not significant. 

  * Multiple options must be separated by a comma. 

  * Words and numbers within each option are separated by one or more spaces or tabs. 

  * Options are not case-dependent. 

  * All options have the form directive = value. 

  * Instead of the equal sign (=), a colon (:) can be used. For example: 
        
        USYS$SYB_PARAMS = disable numerics = on, language: french, step size: 14

## TM support

For TM-enabled logon paths, the following connector options are not supported: 

  * tds packetsize

  * lock level

  * timeout

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")