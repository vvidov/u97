[📋 Table of Contents](../toc.md)

---

# Import User Application Models

  1. Use the Create Script utility to create the following SQL scripts for all relationships in the application model:

     * Enforce referential integrity constraints in DBMS.

     * Drop referential integrity constraints in DBMS.

     * Check relationship constraints.

  2. Add the following statements to all the SQL scripts:
         
         use DatabaseName
         go
         
         set quoted_identifier on|off
         go

where DatabaseName is the name of the database where the entities exist.

  3. Set the ri:uniface MS-SQL connector option in the assignment file.

  4. Execute the Drop referential integrity constraints in DBMS script.

  5. Load the data into the table.

  6. Run the Check relationship constraints script.

  7. Execute the Enforce referential integrity constraints in DBMS script.

  8. Set the ri:dbms MS-SQL connector option in the assignment file.