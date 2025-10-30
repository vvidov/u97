[📋 Table of Contents](../toc.md)

---

# DB2 Connector Options

You can assign connector options by setting USYS$DB2_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector, unless specifically overridden. 

USYS$DB2_PARAMS Option { , Optionn} 

## Options

  * [checks](checks.md "Enable or disable testing for the existence of tables and stored procedures.")

  * default locking

  * field name size

  * field alignment:4

  * hold statements

  * identifiers

  * lock isolation

  * maxlockwait

  * nls

  * nulldefault

  * open statements

  * ri

  * segmented fields

  * step size

  * [table name size](db2TableNameSize.md "Sets the maximum size of table names in the database.")

  * [unicode](db2Unicode.md "Enable or disable Unicode support.")

  * update isolation

## Description

The syntax rules for USYS$DB2_PARAMS are as follows: 

  * Each assignment can be no longer than one line in the assignment file. 

  * Each option may be specified only once. 

  * Multiple options must be separated by a comma. 

  * Parameter names and their values must be separated by a colon (:)

  * The order in which the options are specified is not significant. 

  * When a parameter name consists of more than one word, for example segmented fields, separate the words by exactly one space. Before or after the colon, an arbitrary number of spaces is allowed. For example: 

USYS$DB2_PARAMS = segmented fields : enabled

  * Options are case-insensitive. 

## Compatibility of Connector Options with DB2 U2.1

The following table shows the DB2 U2.1 connector settings, and the corresponding connector settings for DB2 U3.x and higher, if supported:

Table 1. Compatibility of Connector Options with DB2 U2.1 DB2 U2.1 |  |  DB2 U3.x, U4.x  
---|---|---  
Option |  Meaning |  Option  
|  |    
I*none |  iSeries Isolation levels:  |  Not supported  
I*chg or I*ur |  |  lock isolation:uncommitted read (or iso:ur)  
I*cs |  |  lock isolation:cursor stability (or iso:cs)  
I*all or I*rs |  |  lock isolation:read stability (or iso:rs)  
I*rr |  |  lock isolation:repeatable read (or iso:rr)  
CNumber |  Maximum number of cursors |  open statements: Number  
D or D" or D' |  Quoted identifiers |  identifiers:quoted  
E1 |  Return -3 on deadlock |  Not supported; -11 is always returned on deadlock  
E2 |  Keep cursor open on deadlock  |  Not supported  
E3 |  Return success (100) when a delete request encounters a not found error  |  Not supported  
G |  DBCS Graphic support |  nls:on (or nls:enabled)  
HNumber |  Size of the stepped hitlist |  step size:Number  
J |  iSeries Job-scoped commitment control |  Not available. This setting is always on in the new connector and cannot be turned off.  
L |  Optimistic locking |  default locking:optimistic (or locktype:o)  
K |  Store fixed-length Raw as Varchar For Bit Data |  Not supported  
N or N0 or N1 |  Replace NULL with default values |  nulldefault  
O |  Generate overflow tables for oversized records |  segmented fields:off (the default is CLOB on iSeries)  
Q |  Prefix schema name (collection or library name) from the DB2 logon string in sql statements issued using the sql Proc command or SQL workbench |  Not available. The schema name from the logon string is always set as the default library during logon, so no prefixing is needed.  
R |  Referential Integrity by database |  ri:dbms  
T |  Truncate table names to 18 characters |  table name size: 18, field name size: 18  
W |  Translate reserved words |  Not supported. Use identifiers:quoted instead.  
X |  Suppress table existence check on open call |  checks:off (or checks:disabled)  
  
If you need to access tables that were created by the U2.1 connector with the new connector, and the corresponding entities contain segmented fields (for example, fields with packing code SC*), set the new connector option segmented fields to off:.

     USYS$DB2_PARAMS  segmented fields : off

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")