[📋 Table of Contents](../toc.md)

---

# Create Tables for User Models

For each application model: 

  1. Run the Create Table utility and execute the output files to generate SQL scripts to create the necessary tables, indexes and stored procedures.

  2. If you want Sybase to handle referential integrity instead of Uniface:

     1. Set the dbms ri connector option in the application assignment file.

These scripts enable your application to:

        * Enforce declarative referential integrity constraints and database triggers.

        * Drop declarative referential integrity constraints and database triggers.

        * Check relationships in the database for violations of referential integrity.

     2. Add the following to the SQL scripts produced by the Create Script utility:
            
            use DatabaseName
            go

DatabaseName is the database in which the models will be created. 

     3. Execute the SQL script to enforce referential integrity constraints in DBMS.

These files should be created for all relationships. Even if the model does not include a relationship, the model may require referential integrity controls for an overflow table.

  3. Run the syb4xext.sql script in all databases in which stored procedures are used. This script creates the generic table existence procedure U4_EXIST_CHECK.

**Related Information**  

dbms ri

SQL Scripts for Sybase