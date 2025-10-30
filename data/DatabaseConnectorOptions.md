[📋 Table of Contents](../toc.md)

---

#  Database Connector Options

Most Uniface database connectors have optional parameters, known as connector options. Connector options usually set database-specific parameters; some connector options are available on many database connectors. 

Connector options are set in the [DRIVER_SETTINGS] section of the application assignment file, using the following syntax:

USYS$Mnemonic_PARAMS Option1 {, Option2, ... , OptionN}

For more information, see [[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.").

For example.

     [DRIVER_SETTINGS] 
    ORA = U7.1 
    USYS$ORA_PARAMS = open cursors 40, dpa

## Common Connector Options

Connector options that are common to several database connectors are listed as subtopics.

**Subtopics**

  * [checks](checks.md)  
Enable or disable testing for the existence of tables and stored procedures.
  * [create db](create_db.md)  
If the database file does not yet exist, creates a database file in the path specified by the connector setting.
  * default locking  
Set the default locking strategy employed by Uniface.
  * entity names  
Specifies the case for table names.
  * field name size  
Specify the maximum size of field names.
  * hold statements  
Specify whether statements remain open after a commit.
  * identifiers  
Enable all characters to be used in an object or field, including diacritical signs.
  * lock isolation  
Set the isolation level for the database transactions of the connector. 
  * logon timeout  
Set the logon timeout. 
  * maxlockwait  
Set the period a database operation will wait for a database lock to be released.
  * nulldefault  
Replace NULL values with default values.
  * open statements  
Specify the number of statements held open by the connector.
  * record size  
Specify the maximum record size.
  * ri  
Specify whether Uniface or the DBMS is responsible for maintaining referential integrity.
  * segmented fields  
Specify whether segmented fields will be stored to large object data types or to overflow tables.
  * step size  
Set the number of rows the connector selects from the DBMS in each step of the Uniface stepped hitlist. 
  * table name size  
Sets the maximum size of table names in the database. 
  * update isolation  
Specify an isolation level to be used specifically by the lock Proc statement.