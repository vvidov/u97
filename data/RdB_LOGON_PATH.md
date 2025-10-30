[📋 Table of Contents](../toc.md)

---

# Database Access on Rdb 

The U4.1 connector supports multiple connections. You can use path and entity assignments to specify connections, databases, aliases, catalogs, and schemas. 

## Path Assignment

In the following syntax definitions, two items separated by a pipe | symbol is used to denote the OR operator. For example, A|B means that either A or B can be specified. 

Path assignments have the following syntax: 

$PATH RDB:Database{@Connection}{#Alias|#}{.Catalog.Schema|.Catalog}|| 

Table 1. Rdb Path Assignment Syntax Variable  |  Meaning   
---|---  
Database |  Database name (compulsory).   
@Connection |  Connection name with @ as delimiter (optional).   
# Alias |  Alias with # as delimiter (optional).   
#  |  Delimiter # without an alias causes the connector to use the default database handle (optional).   
.Catalog. Schema |  Catalog and schema name for use with multischema databases with . as delimiter (optional).   
.Catalog |  Catalog name starting with . as delimiter (optional).   
  
## Connections

A connection to a database is made by the connector using the connection name specified in the path assignment. The syntax is as follows: 

$PATH RDB:Database{@Connection}{#Alias|#}{.Catalog.Schema|.Catalog}|| 

If no connection name is specified, the connector creates a connection name. 

If another Logon connector request is issued, the connector will check the connection name against existing connections. If the connection name is unknown, the connector creates a new connection. If the connection name is already in use, the connector attaches the specified database to the existing connection. 

You can attach more than one database to one connection. The example below shows three databases that are attached to one Uniface path (and therefore to one Rdb connection): 

    $RDB RDB:<db1><db2><db3>||

The connector detects the symbols and substitutes the values specified in USYS$RDB. For the above example, the three USYS$RDB assignments might be: 

    USYS$RDB_DB1 VMS1::dka0:[databases]development
    USYS$RDB_DB2 VMS2::dka300:[analyse]db94.problems.reproduce
    USYS$RDB_DB3 dka0:[dba.rdb_databases]test

In this example three databases (two remote and one local) are attached to one path (and one connection). In this way they are contained in one transaction. The second database in this example is a multischema databasethe connector will address catalog problems and schema reproduce. Entity assignments are necessary to tell the connector in which of the three databases a table on this path can be found. See Path assignments for details of entity assignments. 

## Connecting Multiple Databases to One Connection

From the previous description it follows that there are two ways to specify the use of two databases on one connection. 

The following is an example of the first method: 

    $RDB1 RDB:[.databases]db1@my_connection||
    $RDB2 RDB:[.development]db2@my_connection||

This example shows two databases, each assigned to separate Uniface paths, but each with the same connection name (my_connection). The advantage of this method is that the entity assignments are simple. One disadvantage is that because all actions for both databases are contained in the same transaction, a commit for $RDB1 will also commit $RDB2. 

The second method of attaching two databases to one connection is by using a single Uniface path with replacement symbols, for example: 

    $RDB RDB:<db1><db2>||
    USYS$RDB_db1 = [.databases]db1
    USYS$RDB_db2 = [.development]db2

The advantage of this method is that it uses one Uniface path. The disadvantage is that you must specify entity assignments to indicate the location of a table. 

## Accessing Multiple Databases

A maximum of 256 databases can be accessed at any one time. When no connection name is specified, each path to Rdb is allocated its own connection and its own transaction. For more information, see Transaction Control on Rdb, and [Paths and Path Assignments](pathsAndAssignments.md "A path is a named route to a resource required by the application. A path can be to a DBMS connector, a network connector, a remote server, a GUI connector, or to another path. A path assignment is a setting that maps a path to the resource. Paths can be redirected to other paths, providing flexibility in configuration.").

If you want to address more than one database, a DEC Distributed Transaction Manager (DECdtm) logfile must be present on your system. DECdtm is part of OpenVMSit implements the two-phase commit protocol that maintains database integrity and consistency when an application uses more than one database. The name of the logfile is SYSTEM$NodeName, where NodeName is the name of your system. 

To create a DECdtm logfile, run the Log Manager Control Program (LMCP) from a privileged (SYSPRV) account: 

    $ RUN SYS$SYSTEM:LMCP
    LMCP> CREATE LOGFILE SYSTEM$NodeName
    LMCP> EXIT

## Multischema Databases vs. Standard Databases

To attach the connector to a database using the multischema option, you must specify catalog and schema names in the path or entity assignments. If you do not do this, the connector assumes that the database was created with the multischema option off. 

An example of a path assignment with a catalog and schema: 

    $RD1 RDB:company_db.sales.europe||

This tells the connector that the database to be used is company_db. The specification of catalog sales and schema europe tells the connector that we are dealing with a multischema database. (The connector generates an alias and a connection name because none is specified.) 

You can specify a path assignment without catalog and schema names, if you specify the catalog and schema names in an entity assignment. 

## Entity Assignments

Entity assignments have the following syntax: 

ENT.CS $PATH:{<xxx>}{Catalog!Schema! | Schema!}Table

Table 2. Rdb Entity Assignment Syntax Variable  |  Meaning   
---|---  
<xxx> |  Indicates the database where symbols are used to specify multiple databases on the corresponding path assignment.   
Catalog! Schema!  |  Catalog and schema name to replace the catalog and schema specified in the definition of $PATH.   
Schema!  |  Schema to replace the default schema specified in the definition of $PATH.   
Table |  Table name.   
  
When a path has been defined using symbols, and the associated entity assignment does not contain a symbol to indicate which of the databases defined in the path contains the entity, the connector uses the first symbol from the path assignment as the default. 

## Using Rdb for the Uniface Repository

The Uniface system information can be stored in Rdb. When you do this, bear in mind that it is not possible to attach databases to a connection when a transaction is active on that connection. To overcome this you must either map all paths needed for the Uniface system information ($UUU, $IDF, and $SYS) to one path, and that path to Rdb, or use three connections for these three Uniface paths. 

An example of a set of assignments that can cause problems is as follows: 

    $UUU RDB:development_db@fast||
    $IDF RDB:development_db@fast||
    $SYS RDB:development_db@fast||

All Uniface paths address the database development_db using connection fast. However, because you cannot use the method described previously to open these three paths before a transaction is started, these assignments will not function. 

An example that can overcome this problem is as follows: 

    $RDB RDB:development_db||
    $UUU $RDB
    $IDF $RDB
    $SYS $RDB

Here all Uniface paths are mapped to one path and one connection with a connector-generated name to Rdb. 

An example of another method where each Uniface path has its own path to Rdb and its own connection is as follows: 

    $UUU RDB:development_db||
    $IDF RDB:development_db||
    $SYS RDB:development_db||

## Aliases

The connector uses the database alias specified in the path assignment. When neither #Alias or # is specified, the connector generates an alias. This alias will be the database name. If, however, the database name starts with a digit, the connector puts the letter a in front of the database name. If the alias is already in use, the new alias generated will have a sequence number suffix. 

The following example is a path to the multischema database company_db with alias company on the connection work, where sales is the catalog and usa is the schema. 

    $PATH RDB:company_db@work#company.sales.usa||

It is also possible to use replacement symbols (enclosed by greater than and less than symbols (<>)) in path assignments. For example: 

    $PATH RDB:<xxx><yyy>...<zzz>||

The connector later replaces these symbols (<xxx>, <yyy> through <zzz>) with their actual values. 

Each of the symbol values must be specified in the assignment file in the following way: 

USYS$RDB_xxx = Database{#Alias|#}{.Catalog.Schema|.Catalog} 

where xxx matches the symbol used in the path assignment. 

When $RD2 is defined as: 

    $RD2 RDB:company_db@work#company

the assignment: 

    TAB1.CS $RD2:sales!usa!sales_this_year

causes the connector to locate table TAB1 from application model CS in database company_db, catalog sales and schema usa. The table name will be sales_this_year. 

When $RDB is defined as: 

    $RDB RDB:<db1><db2>||
    USYS$RDB_db1 = [.databases]db1
    USYS$RDB_db2 = [.development]db2

the assignment: 

    TAB1.CS $RDB:<db1>table1

causes the connector to locate table TAB1 from application model CS in database [.databases]db1. This database together with database [.development]db2, uses one Uniface path $RDB. The table name is also remapped to table table1. 

![Note icon](../images/note_icon.gif)Note:  The assignment: TAB1.CS $RDB:table1 gives the same result, because the connector uses the symbol < db1> as the default. 

**Subtopics**

  * Open/Close Support on Rdb  

  * [Create Database Names in Rdb V7.0](Create_database_names_in_RdB_V7_0.md)  

**Related Information**  

[Paths and Path Assignments](pathsAndAssignments.md "A path is a named route to a resource required by the application. A path can be to a DBMS connector, a network connector, a remote server, a GUI connector, or to another path. A path assignment is a setting that maps a path to the resource. Paths can be redirected to other paths, providing flexibility in configuration.")