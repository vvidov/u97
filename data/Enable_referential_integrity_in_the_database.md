[📋 Table of Contents](../toc.md)

---

# Enable Referential Integrity in a Microsoft SQL Server Database

Use the SQL scripts in the distribution set to enable referential integrity in the database. 

To enable referential integrity in the database: 

  1. Set the DBMS ri MSS connector option in the assignment file.

  2. Add the following to the appropriate SQL scripts:
         
         use DatabaseName
         go

where DatabaseName is the name of the database where the entities exist.

  3. Execute the SQL scripts to create referential integrity.

  4. Load the data into the tables.

  5. Add the following to the appropriate SQL scripts:
         
         use DatabaseName
         go

where DatabaseName is the name of the database where the entities exist.

  6. Execute the SQL scripts to verify the referential integrity.

  7. To delete the referential integrity constraints in the database, add the following to the appropriate SQL scripts:
         
         use DatabaseName
         go

where DatabaseName is the name of the database where the entities exist.

  8. Execute the SQL scripts to drop referential integrity constraints.