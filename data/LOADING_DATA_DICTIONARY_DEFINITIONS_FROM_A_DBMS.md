[📋 Table of Contents](../toc.md)

---

# Importing Data Definitions From a DBMS

For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility. 

## Before You Begin

The Load Definitions utility is only supported for selected databases. For more information, see [Supported Uniface Database Utilities](DatabaseUtilities.md "Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity") and [Load Definitions Utility](LoadDefs.md "The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.").

Before using Load Definitions:

  * You must define a path in the assignment file to enable Uniface to access the database containing the definitions you want to import. Some databases require special entity assignments.

  * You may need to disable the use of stored procedures, if these are supported by the DBMS. Consult the Stored Procedures topic for your DBMS connector. For more information, see SQL and Stored Procedures Support.

  * You must have the appropriate privileges to read your DBMS system tables. 

For more information, see the Load Definitions topic for the specific database connector.

To import data definitions from a DBMS:

  1. In the Development Environment, click the Load Definitions icon and select the database you want to read from. 

Alternatively, choose Go To ► Administration ► Exchange Models ► Load Definitions.

  2. Select the model in which to load the definitions, or click the New Object icon to create a new one. 

  3. If prompted for an owner, schema, namespace or path, enter this information. The DBMS you select determines whether this information is required. 

The Load Definitions dialog is displayed, showing the entities available in the database, schema, or namespace (on the left).

  4. Use the Add and Remove buttons to populate the list of tables to be loaded (on the right). 

  5. Click Load to load the dictionary definitions.

Uniface reads the data dictionary in your DBMS, and creates or updates the specified application model.

When the Load Definitions utility completes, a completion message appears on the message line. If warnings or errors were encountered, details are provided in the message frame. Press `[Ctrl+M]` to display the message frame.

  6. Open the application model to review the model, enhance the entity and field definitions, create relationships, and so on. For more information, see [Modeling the Application](Define_an_application_model.md "The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.").

## What to Do Next

To select another DBMS, choose File ► Open DBMS.

To select another application model, choose File ► Open Model.

**Related Information**  

[Load Definitions Utility](LoadDefs.md "The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.")

[Load Definitions Utility for DB2](DB2U_LOAD_DEFS.md "The Load Definitions utility is supported for DB2. It loads database table definitions from the data dictionary of the selected DBMS into the Uniface model.")

[Load Definitions Utility for DB2 on iSeries](DB2_LoadDefsiSeries.md)

[Load Definitions Utility for Informix](INF_LOAD_DEFS.md "The Load Definitions utility is supported for Informix databases.")

Load Definitions Utility for Oracle

Load Definitions Utility for PostgreSQL

Load Definitions Utility for Rdb

[Database Connectors](DBMSConnectors.md "To access, retrieve, and store data, Uniface provides database connectors that translate Uniface I/O requests into the target database's data definition and manipulation languages.")

Paths and Path Assignments