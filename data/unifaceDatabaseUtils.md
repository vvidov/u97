[📋 Table of Contents](../toc.md)

---

# Uniface Database Utilities

Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity. For some databases, it is also possible to load database definitions into a Uniface application model, facilitating application development for existing databases. 

Support for these utilities varies with the database. For more information, see [Supported Uniface Database Utilities](DatabaseUtilities.md "Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity").

**Subtopics**

  * Create Script Utility  
The Create Script Utility generates DBMS-specific SQL scripts for maintaining referential integrity in the DBMS. 
  * [Create Table Utility](Create_Table_utility.md)  
The Create Table utility generates SQL command scripts needed to build the database tables required for the application data. 
  * [Load Definitions Utility](LoadDefs.md)  
The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.