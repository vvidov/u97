[📋 Table of Contents](../toc.md)

---

# Database Access on DB2

## Logon Path

In the assignment file under the [PATHS] section, enter a path in the following format: 

$DB2 DB2: {ServerName}:{Database} | {DB2UserName} | {DB2Password}

or append it after a TCP path to access a DB2 database remotely:

$DB2 TCP:Machine+Port | OS-User | OS-Password \+ DB2: {ServerName}:{Database} | {DB2UserName} | {DB2Password} 

  * ServerNamename of the database server or local relational database directory entry (on iSeries). 

  * Databasedatabase name; optional if a default database is specified in the ODBC DSN (Data Source Name)

  * DB2UserName and DB2Passworduser and password for the DB2 database. The user name is not case-sensitive, but the password is. Optional for iSeries.

For more information, see Logon Path on iSeries.

## Open and Close Support

Both the open and close Proc instructions are fully supported.

## Ownership

Except on iSeries, entities are created by default in a schema that is named after its creator. If you want to access entities owned by someone else, it is probable that the tables reside in a schema named after that person, and not in your default schema. To access them, you must direct these entities in the [ENTITIES] section of the assignment file. 

In the following example, all the entities in the application model FRED are defined as belonging to JANE: 

     [ENTITIES] 
    *.FRED $DB2:JANE.*.* 

The following assignments make the tables created and owned by user USYSDB2 available to other users: 

     *.TEXT     $DB2:USYSDB2.*.*
    UOBJ.*     $DB2:USYSDB2.*.* 
    USYSANA.*  $DB2:USYSDB2.*.* 
    *.DICT     $DB2:USYSDB2.*.* 

You may want to tailor these assignments to control exactly which tables or entities users share and for which tables separate copies should be made. 

**Subtopics**

  * Logon Path on iSeries  

**Related Information**  

Database Access

Paths and Path Assignments

open

[close](close.md "Log off from the specified path or from all paths.")