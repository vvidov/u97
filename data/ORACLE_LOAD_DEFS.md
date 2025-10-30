[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility for Oracle

The Load Definitions utility is supported for Oracle databases. 

By default, the Load Definitions utility loads tables, but not views. If you want to load both tables and views, do the following: 

  1. Run the ora6xloa.sql script, which is available in the installation directory. The script creates a view that enables Uniface to load both tables and views. This view must be present in every Oracle schema on which you want to run the Load Definitions utility. You can accomplish this in one of the following ways: 

     * Create the view in every schema

     * Create the view in one schema, and create a public synonym for the view 

     * Create the view in one schema, and create private synonyms for the view in the schemas on which you want to run the Load Definitions utility 

  2. Add the following line to your assignment file: 
         
         USER_TABLES.ORA6 = UNIFACE_TABLES.*

You may specify this assignment in the usys.asn assignment file in the adm directory (or userver.asn in the adm directory. 

  3. Ensure that the logon path $ORA is defined in the assignment file. This is necessary when loading the schema objects of the user specified in this logon path. 

  4. Run the Load Definitions utility on the logon path $ORA. 

![Note icon](../images/note_icon.gif)Note: Load Definition does not work with the default settings of U6.x connectors, because U6.x connectors do not support LONG/LONG RAW data types. However, the Oracle system table USER_TAB_COLUMNS contains a DATA_DEFAULT column, which is of type LONG. To make Load Definition function with U6.x connectors, use the connector setting u4_compatibility.

The Load Definitions utility loads tables as modifiable entities, and it loads views as non-modifiable entities. However, some views are modifiable. For this reason, you should review the application model which is loaded by the Load Definitions utility. 

## Mapping Oracle Storage Formats

The Load Definitions utility maps Oracle storage formats to Uniface data types and packing codes as shown in the following table: 

Table 1. Oracle to Uniface Storage Mappings Oracle Storage Format |  Uniface Data Type and Packing Code   
---|---  
Char  |  S, Cn  
Varchar2  |  S, VCn  
Varchar  |  S, VCn  
Number  |  N, Cn (Precision defined, but no scaling)  N, Ci.j (Precision and scaling defined)  F, F8 (No precision or scaling defined)   
Date  |  E, E   
Long  |  S, SC*   
Long Raw  |  R, SR*   
RowID  |  Not supported   
Mlslabel  |  Not supported   
Raw Mlslabel  |  Not supported   
CLOB |  S, SC*  
BLOB |  S, SR*  
TIMESTAMP(6) |  Combined Date Time, E12  
TIMESTAMP(7) |  Combined Date Time, E13  
TIMESTAMP(8) |  Time, T5  
TIMESTAMP(9) |  Time, T6  
  
Fields with data type S (String) have the default syntax FUL. For more information, see [$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).").

## Loading Primary and Candidate keys, and Indexes

The Load Definitions utility loads primary keys in different ways depending on the defined constraints. The primary keys are loaded as follows: 

  * If Oracle primary key constraints are defined, they are always loaded as primary keys, regardless of whether the Oracle primary key constraint is in an enabled or disabled state. 

  * If no primary key constraint is defined, but one or more unique indexes or enabled unique key constraints are defined, one of them is arbitrarily chosen to be the primary key. 

  * If there are no primary key or enabled unique key constraints, and no unique indexes defined in Oracle, no primary key is loaded. 

Oracle unique indexes and enabled unique key constraints are loaded as candidate keys by the Load Definitions utility. The only exception to this is when a unique index or an enabled unique key constraint has already been chosen to be the primary key. Disabled unique key constraints are not loaded. 

Oracle non-unique indexes are loaded as indexes by the Load Definitions utility. 

**Related Information**  

[Load Definitions Utility](LoadDefs.md "The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.")

[Importing Data Definitions From a DBMS](LOADING_DATA_DICTIONARY_DEFINITIONS_FROM_A_DBMS.md "For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility.")