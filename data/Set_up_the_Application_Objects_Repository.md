[📋 Table of Contents](../toc.md)

---

# Set up the Repository

Use the SQL scripts provided in the distribution set up a database as the Uniface Repository. 

  1. Set the uniface ri MSS connector option in the assignment file.

  2. Add the following statements to the appropriate SQL scripts:
         
         use DatabaseName
         go

where DatabaseName is the name of the database where the entities exist.

  3. Execute the SQL scripts to create the Repository tables.

  4. If the referential integrity constraints are to be handled by Uniface, you can now import the user application models.

If the referential integrity constraints are to be handled by the database, you need to enable your database for handling referential integrity constraints. After you have done this, import the user application models.