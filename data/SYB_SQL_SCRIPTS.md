[📋 Table of Contents](../toc.md)

---

#  SQL Scripts for Sybase

Uniface provides a complete set of SQL scripts for creating Repository tables and creating referential integrity constraints and rules. Additional scripts are provided for upgrading procedures.

These scripts can be used to: 

  * Implement row-level locking support. 

  * Verify referential integrity by checking if any non-NULL foreign keys are missing a corresponding key in the related table. 

  * Upgrade each model in the Repository. 

![Note icon](../images/note_icon.gif)Note:  The SYB connector requires DBMS referential integrity to be enabled when loading referential integrity scripts, otherwise Uniface supports referential integrity and the SQL scripts are not required. 

Before executing the scripts, add the following to the beginning of each script: 

     use DatabaseName
    go

DatabaseName is the database in which the models will be created. 

For more information, see [Create Tables for User Models](Create_tables_for_user_models.md).

## Existence Check Procedure

The sybVrext.sql script creates the generic table existence procedure U4_EXIST_CHECK. This script must be run in all databases in which Uniface is used, unless procedures are disabled with the [disable procs](disable_procs.md "Disable the use of all stored procedures.") SYB connector option. 

![Note icon](../images/note_icon.gif)Note:  If sybVrext.sql is not run in all databases and procedures are enabled (the disable procs connector option is off), any attempt to open a table in a database where the existence check procedure does not exist will fail. 

If stored procedures are enabled, the SQL script sybVrext.sql must be executed to create the per database table existence check procedure. Also, the SYB connector options must be entered correctly. If an illegal option is entered, an error will be raised. 

**Related Information**  

[Database Scripts](DatabaseScripts.md "For most supported databases, Uniface provides a set of SQL scripts to create the tables required for a Uniface Repository, and ensure their referential integrity. Depending on the database, other scripts may be provided.")