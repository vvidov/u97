[📋 Table of Contents](../toc.md)

---

# Disabling Referential Integrity for Batch Processing

To disable referential integrity in the database when loading large amounts of data, you need to drop and re-create the relationship in the database. Use the SQL Integrity Utility to generate the required scripts

  1. For each application model:

     1. Create SQL scripts for all relationships in the application model. Choose all options in the Create Script form.

     2. Configure the connector for Uniface referential integrity support.

     3. Execute the script to drop referential integrity constraints. 

     4. Load the data into the table.

     5. Run the script to check relationship constraints. 

     6. Execute the script to enforce referential integrity constraints.

     7. Configure the connector for DBMS referential integrity support.

  2. For the Repository:

     1. Configure the connector for Uniface referential integrity support.

     2. Execute the SQL script files to drop referential integrity constraints.

     3. Load the data into the tables.

     4. Execute the SQL script files to verify the referential integrity.

     5. Execute the SQL files to enforce referential integrity.

     6. Configure the connector for DBMS referential integrity support.

**Related Information**  

[Generating Referential Integrity Scripts](CREATING_REFERENTIAL_INTEGRITY_SCRIPTS.md)