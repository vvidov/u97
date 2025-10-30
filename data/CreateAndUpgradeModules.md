[📋 Table of Contents](../toc.md)

---

# Create or Upgrade Modules for Rdb

Use the Create Table utility to generate an SQL script that creates all tables and associated module specifications and module bodies.

New Uniface or RDB connector releases may involve changes in connector functionality that require all modules to be updated. Upgrade modules if you need to:

  * Add modules to tables for which the modules were not yet created. 

  * Upgrade all modules to the current major and minor module version of the RDB connector. 

  * Update modules to reflect changes in the application model. 

![Note icon](../images/note_icon.gif)Note: 

If you have any doubts about whether all modules are up-to-date, perform the module upgrade procedure. This ensures that all modules are up-to-date. 

If you want to create both the tables and the modules, use the normal functionality of the Create Table utility and not this upgrade procedure. 

When performing the upgrade procedure, you do not need to drop the old modules first, because Uniface generates the statement DROP MODULE ...

When you change the name of an entity, remove an entity, or change the application model in such a way that an entity no longer has an associated module, the upgrade procedure does not drop the modules which are no longer used. This is harmless, although the old modules waste space in the database. For this reason, you are advised to drop all modules in a database before performing the upgrade procedure. 

  1. To create modules:

     1. Before you can use the Create Tables utility, set one of the connector options H or J (stored proc halt or stored proc nohalt)

     2. Use the Create Table utility to generate an SQL script that creates all tables and associated module specifications and module bodies.

     3. Execute the generated SQL script using the Rdb SQL utility. 

  2. To upgrade modules:

     1. Set the connector option M upgrade modules with the USYS$RDB_PARAMS assignment.

     2. Run the Create Table utility for the tables associated with the modules you want to upgrade. Because the upgrade modules assignment is set, the Create Table utility only generates the statements required to upgrade the modules, and does not generate statements to create tables and indexes.

     3. Execute the generated SQL script using the Rdb SQL utility. You can only create the modules in a database that already contains the associated tables. 

     4. Test your applications with the new modules. 

     5. Remove the upgrade modules connector option from the USYS$RDB_PARAMS assignment. 

**Related Information**  

Upgrade from the Rdb U2.x to the Rdb U4.1 Connector