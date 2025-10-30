[📋 Table of Contents](../toc.md)

---

# Ingres Connector Options

You can assign connector options by setting USYS$INS_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. 

USYS$INS_PARAMS Option { , Optionn} 

## Options

  * [A](A.md "Enable alignment mode to define entities up to 2000 bytes.")enable alignment mode 

  * [C](C.md "Set maximum number of cursors.")set maximum number of cursors

  * [D](D.md "Set default locking to optimistic.")set default locking to optimistic

  * [F](F.md "Set prefetch rows to the size of one step in the hitlist.")set prefetch rows to the size of one step in the hitlist

  * [H](H.md "Set the step size of the hitlist.")set step size of the hitlist

  * Iallow DBMS to handle referential integrity

  * Lset maximum number of locks

  * Orestrict to Open/SQL

  * Puse Ingres stored procedures

  * Rset readlock to shared

  * Sset maximum number of prepared statements

  * Tset the default storage type for table creation

  * Wset wait time for lock release

  * Xreturn a value to $status when executing SQL-stored procedures

  * Zset row-level locking

## Description

The minimum number of statements must be greater than or equal to the maximum number of cursors. If the maximum number of statements is less than the maximum number of cursors, the connector cannot operate properly. 

The connector option O should not be combined with option P. If you do combine these parameters, the connector does not allow you to log on. 

The K option (Knowledge Manager available on engine) is no longer available. 

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")