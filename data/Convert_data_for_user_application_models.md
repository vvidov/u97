[📋 Table of Contents](../toc.md)

---

# Convert Data for User Application Models

  1. Use the Create Script utility to create the following SQL scripts for all relationships in the application model:

     * Enforce referential integrity constraints in DBMS.

     * Drop referential integrity constraints in DBMS.

     * Check relationship constraints.

  2. Add the following to all of the SQL scripts:
         
         use DatabaseName
         go

DatabaseName  is the name of the database where the entities exist.

  3. Set the dbms ri SYB connector option off.

  4. Execute the Drop referential integrity script.

  5. Load the data into the table.

  6. Execute the Check relationship script.

  7. Execute the Enforce referential integrity script.

  8. Set the dbms ri connector option on.

**Related Information**  

dbms ri