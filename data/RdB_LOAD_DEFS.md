[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility for Rdb

The Load Definitions utility is supported for Rdb databases.

To load definitions: 

  1. Before you can use the Load Definitions utility for a multischema database, you must add the following line to the assignment file:

$RDB RDB:DatabaseName.rdb$catalog.rdb$schema

  2. For each entity you want to import, select the table and click Add. 

  3. Click Load to load the dictionary definitions. This displays the Specify Database Name form. 

  4. Enter the following Database Name:

"DatabaseName.RDB$CATALOG".rdb$schema

**Related Information**  

[Load Definitions Utility](LoadDefs.md "The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.")

[Importing Data Definitions From a DBMS](LOADING_DATA_DICTIONARY_DEFINITIONS_FROM_A_DBMS.md "For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility.")

Database Access on Rdb