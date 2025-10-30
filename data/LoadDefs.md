[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility

The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.

![Note icon](../images/note_icon.gif)Note: The Load Definitions utility is not supported for all databases. For more information, see [Supported Uniface Database Utilities](DatabaseUtilities.md "Uniface provides utilities that can be used to generate scripts for creating tables for application databases, and ensuring their referential integrity").

## Functionality

The Load Definitions utility reads the data dictionary in your DBMS, and creates or updates the specified application model with entities and fields based on the imported definitions. More specifically:

  * It attempts to create a new entity in the application model for each table retrieved from the DBMS dictionary. The name of the table is converted to uppercase in Uniface. If an entity already exists for that table name, no new entity is created. 

  * it assigns each column name to the corresponding entity as a field. The appropriate data type and interface definition are automatically defined for each field property.

  * If possible, it creates key definitions for the indexes on each table. Uniface searches for a unique index to use as the primary key. If the table has multiple unique indexes, for most DBMSs, it creates the primary key based on primary key constraints, but it could also use the first index encountered. Other indexes become candidate keys or indexes.

  * For some databases, it also loads relationships and foreign keys.

Depending on the DBMS, the Load Definitions utility may provide additional functionality. For example, for Oracle, it is possible to create non-modifiable entities based on views, and for Sybase it is possible to import relationships. For more information, consult the Load Definitions topic for the specific database connector.

## Using Load Definitions

Before using the utility, you need to configure Uniface to access the data dictionary of the DBMS. The precise paths and assignments required vary with the DBMS. You must also have the appropriate privileges to read DBMS system tables. 

Load Definitions is available in the Development Environment. To start the utility, click the Load Definitions icon. Alternatively, choose Go To ► Administration ► Exchange Models ► Load Definitions.

For more information, see Importing Data Definitions From a DBMS.

## Messages

When the Load Definitions utility completes, one of the following completion messages appears on the message line: 

  * 6857 - Load definitions loaded: N tables loaded

No warnings and errors were detected during loading: 

  * 0601 - Load definitions succeeded; see message frame.

Warnings were generated during the successful storage of the application model. These warning messages are printed in the message frame. 

  * 0602 - Load definitions failed; see message frame.

Load Definitions detected one or more errors while loading dictionary information. The application model could not be stored. Refer to your message frame for detailed information.

Errors that may be reported in the message frame include the following:

  * [5012 Unexpected retrieve/x status Status on object Object, table TableName](5012.md "The retrieve/x statement failed.")

  * [6857 Load Definitions successful: N tables loaded.](6857.md "No warnings or errors were detected while loading the DBMS data Repository information.")

  * [6858 Unsupported data type Type for field Field.](6858.md "The data type found for the column in the Repository is not supported by the current database connector. The field is either data type Text or Byte.")

  * [6859 Unknown data type DataType for field FieldName](6859.md "The data type found for the column in the Repository is unknown to Load Definitions.")

  * [6861 Table TableName does not have a primary key.](6861.md "Based on the Repository information, Load Definitions was unable to define a primary key for the specified table. This can be because a primary key constraint, unique constraint or unique index are not defined on the table.")

  * [6862 Table TableName already exists](6862.md "You are attempting to load a duplicate definition of the specified object into the Repository, or you have selected a table or view with an identical name but a different owner.")

  * [6863 Group Name already exists.](6863.md "You are attempting to load a duplicate definition of the specified object into the Repository, or you have selected a table or view with an identical name but a different owner.")

  * [6864 Field FieldName already exists](6864.md "You are attempting to load a duplicate definition of the specified object into the Repository, or you have selected a table or view with an identical name but a different owner.")

  * [6867 Index IndexName on table TableName already exists.](6867.md "You are attempting to load a duplicate definition of the specified object into the Repository, or you have selected a table or view with an identical name but a different owner.")

  * [6868 Error when writing application model ModelName](6868.md "A serious error occurred while attempting to store the specified object in the Repository. A DBMS-specific error message is printed to the message frame by Uniface.")

  * [6869 Error when writing table TableName](6869.md "A serious error occurred while attempting to store the specified object in the Repository. A DBMS-specific error message is printed to the message frame by Uniface.")

  * [6870 Error when writing group Name](6870.md "A serious error occurred while attempting to store the specified object in the Repository. A DBMS-specific error message is printed to the message frame by Uniface.")

  * [6871 Error when writing field FieldName](6871.md "A serious error occurred while attempting to store the specified object in the Repository. A DBMS-specific error message is printed to the message frame by Uniface.")

  * [6874 Error when writing index IndexName on table TableName](6874.md "A serious error occurred while attempting to store the specified object in the Repository. A DBMS-specific error message is printed to the message frame by Uniface.")

  * [6881 Load definitions from DBMS generated Number warnings and Number errors.](6881.md "Information generated at the end of the Load Definitions process for certain DBMSs.")

  * [6884 Table TableName has no indexes.](6884.md)

  * [6886 Cannot find index fields for index IndexName](6886.md "Load Definitions was unable to retrieve index fields for the specified index. This message indicates an internal error in either the Repository or the Load Definitions process. Contact your Uniface representative.")

**Subtopics**

  * Importing Data Definitions From a DBMS  
For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility. 

**Related Information**  

[Load Definitions Utility for DB2](DB2U_LOAD_DEFS.md "The Load Definitions utility is supported for DB2. It loads database table definitions from the data dictionary of the selected DBMS into the Uniface model.")

[Load Definitions Utility for DB2 on iSeries](DB2_LoadDefsiSeries.md)

[Load Definitions Utility for Informix](INF_LOAD_DEFS.md "The Load Definitions utility is supported for Informix databases.")

Load Definitions Utility for Oracle

Load Definitions Utility for PostgreSQL

Load Definitions Utility for Rdb