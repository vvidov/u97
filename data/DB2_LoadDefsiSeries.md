[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility for DB2 on iSeries

To load table definitions into the Uniface model:

  1. For tables that reside in collections created using the create collection or create schema SQL command, direct the DB2 path in the Uniface Server (UServer) assignment file to point to the collection.

For example:
         
         $DB2  DB2:Rdbdire:MYLIB|User|Password
         $DEF $DB2

Alternatively, you can specify the path in the IDF client assignment file in the following way:
         
         $DB2  TCP:iSeries+Port|OS-user|OS-password
             + DB2:Rdbdire:MYLIB|DB2User|DB2Password

For definitions of physical files that reside in a normal library (rather than a collection), you cannot specify the name of this library in the assignment file path, because this library will not contain a SYSTABLES table that can be queried. 

Instead, specify the library QSYS2.This library contains a SYSTABLES catalog table that contains references to all the files in the system. Therefore, the load definitions dialog will display all files owned by the specified user in all libraries on the system. Note, however, that when a physical files definition is loaded that does not have a key or whose key does not have to be unique, the entity will be created without a key; you must assign key fields manually after the entity has been created. 

  2. In the Development Environment, choose Go To ► Administration ► Exchange Models ► Load Definitions.

  3. In the list of connectors, choose the DB2 connector with description DB2/AS400 and click OK. 

  4. Choose a model into which the entities must be created, and click OK.

  5. In the Specify Owner dialog, specify the iSeries user profile name that owns the tables you wish to load, and click OK. 

The catalog table SYSTABLES within library MYLIB will be queried for tables owned by this user profile and will be shown on the left side of the dialog. 

  6. Choose the ones you need and click Add. 

  7. Repeat this for all tables you wish to load as entities into the chosen model. 

  8. Click Load to load the tables.

**Related Information**  

Load Definitions Utility

Importing Data Definitions From a DBMS