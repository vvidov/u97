[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility for Informix

The Load Definitions utility is supported for Informix databases.

## Functionality

The Load Definitions utility loads the following objects into Uniface: 

  * Tables and views
  * Primary key and unique constraints 
  * Unique and duplicate indexes
  * Relationships and foreign keys 
  * Columns per table or view 

![Note icon](../images/note_icon.gif)Note:  The Load Definitions utility cannot be used in combination with the delimident only connector option. For more information, see [delimident](delimit.md "Delimit all database object names.").

## Using the Load Definitions Utility

If you want to use the Load Definitions for Informix, add the following entries to your assignment file: 

     [ENTITIES]
    *.inf_ol informix.*.*

This ensures that you read those files in Informix which are otherwise not visible. This is especially necessary if you are using an Informix ANSI database. 

When you start the Load Definitions utility, choose the Informix version (Informix SE or Informix OL). You will be prompted to choose or create an application model in which to load the definitions. Use the utility to define the table definitions you want to load. For more information, see Importing Data Definitions From a DBMS.

## Entities

Uniface entities are derived from the tables and views as defined in the data dictionary. The name of the table or view is converted to uppercase in Uniface. If an entity with the same name already exists, Uniface does not overwrite it. 

## Indexes

Uniface indexes are derived from the primary key, unique constraints, and table index definitions. 

The primary key and unique constraints are considered first when loading the Uniface index, with the following considerations: 

  * If there is a primary key constraint, that primary key becomes the Uniface primary key. 

  * If there is no primary key constraint, any unique constraint is used as the Uniface primary key. 

  * If there is no primary key and no unique constraint, the first unique index becomes the Uniface primary key. 

  * If there is no primary key, unique constraint, or unique index, a warning is generated and an empty Uniface primary key is defined. 

If the specified index already exists in the application model, a warning message is generated. 

## Fields

Uniface fields are derived from the Informix column definitions for the selected table or view. The column names are converted to uppercase. 

Table 1. Informix to Uniface Data Type Mappings Informix Data Type |  Length  |  Uniface data type  |  Packing code   
---|---|---|---  
Char  |  n |  S  |  Cn  
Smallint  |  \-  |  N  |  I2   
Integer  |  \-  |  N  |  I4   
Float  |  \-  |  F  |  F8   
Smallfloat  |  \-  |  F  |  F4   
Decimal  |  m.n |  N  |  Cm.n  
Serial  |  \-  |  S  |  A10   
Date  |  \-  |  D  |  D3   
Money  |  \-  |  N  |  M2   
Datetime  |  \-  |  E  |  E10   
Varchar  |  n |  S  |  VCn  
Interval  |  \-  |  S  |  Cn   
Byte  |  n |  R  |  SR*   
Text  |  n |  S  |  SC*   
Nchar  |  n |  S  |  Cn  
Nvarchar  |  n |  S  |  VCn  
  
Fields with data type S (String) have the default syntax FUL. For more information, see [$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).").

![Caution icon](../images/caution_icon.jpg)Caution:

Informix serial fields should _not_ have a syntax of FUL. 

The Informix interval storage format is not fully supported by the INF connector. Fields of this type can, however, be handled by Uniface, which reads and stores them as though they were character strings. The appropriate length of such a character string is calculated using information from the data dictionary. 

The Informix NLS data types Nchar and Nvarchar formats are not supported by Uniface with a different packing code. Fields of this type are loaded for Informix as normal Char and Varchar fields. To use them, set the connector option nls. 

![Note icon](../images/note_icon.gif)Note:  Attempts to load a field which already exists in Uniface result in a warning message. When specifying which tables or views to load, you cannot exclude fields as this can cause problems in selecting the index field definitions. 

## Relationships and Foreign Keys

Uniface relationships are derived from the Informix referential integrity constraints and the index definitions of the tables concerned. The Load Definitions utility determines which relationships exist when reading the definitions of the many entity. The foreign key and table name of the one entity can be derived from the Informix referential integrity constraints. 

The Delete constraint for referential integrity is set to REStricted or CAScading. 

If a relationship already exists in your Uniface application model, a warning is issued. 

Triggers used for referential integrity are not loaded by the Load Definitions utility. 

## Messages

When the Load Definitions utility completes, one of the following completion messages appears on the message line: 

  * 6857 - Load definitions loaded: N tables loaded.

No warnings and errors were detected during loading: 

  * 0601 - Load definitions succeeded; see message frame.

Warnings were generated during the successful storage of the application model. These warning messages are printed in the message frame. 

  * 0602 - Load definitions failed; see message frame.

Load Definitions detected one or more errors while loading dictionary information. The application model could not be stored. Refer to your message frame for detailed information.

**Related Information**  

Load Definitions Utility

Importing Data Definitions From a DBMS