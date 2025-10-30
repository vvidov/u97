[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility for PostgreSQL

The Load Definitions utility is supported for PostgreSQL databases.

##  Functionality 

The Load Definitions utility loads the following objects into Uniface: 

  * Tables (not views) 
  * Columns
  * Indexes (primary key, unique index, normal index) 

For all columns an attempt is made to translate the data type. If this is not possible, a warning is issued and no field is added to the entity. Processing continues to the next column. 

Relationships and foreign keys are not loaded. 

## Using the Utility

  1. Before using the Load Definitions utility, add the connector to the [DRIVERS] and [PATHS] sections of your assignment file. For more information, see [Configuring Database Access](pgsInstallConfig_94BD0F165A334508BD13A668E73A58EC.html#concept_94BD0F165A334508BD13A668E73A58EC__section_BAE0A88AB2DD4718B6EFDFBBC22F4DFD).

  2. To ensure that Uniface can read the PostgreSQL catalog tables that are in the pg_catelog schema, add the following entries to your assignment file:
         
         [ENTITIES]
         *.PGS = $PGS:pg_catalog.*.*

  3. In the Development Environment, run the Load Definitions utility. 

After you start the Load Definitions utility for PostgreSQL you will need to choose or create and application model in which to load the definitions, and you will need to provide the namespace. 

For more information, see [Importing Data Definitions From a DBMS](LOADING_DATA_DICTIONARY_DEFINITIONS_FROM_A_DBMS.md "For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility.").

  4. After importing the definitions, edit the model to review and enhance the definition of the entities and fields, create relationships, and so on. For more information, see [Modeling the Application](Define_an_application_model.md "The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.").

## Entities

Uniface entities are derived from the PostgreSQL tables as defined in the PostgreSQL catalog. The name of the table is converted to uppercase in Uniface. If an entity with the same name already exists, Uniface does not overwrite it.

## Indexes

Uniface indexes are derived from the PostgreSQL indexes. In the PostgreSQL catalog, an index has Boolean flags for Is Primary Key and for Is Unique. 

  * An index with the Is Primary Key  flag becomes the primary key of the Uniface entity.

  * An index with the Is Unique flag will becomes a candidate key for the Uniface entity.

  * All other indexes will become Uniface indexes. 

If there no primary key, a warning is generated. In this case you need to manually define a primary key for the entity in the application model. 

## Fields

Uniface fields are derived from the PostgreSQL column definitions. The column names are converted to uppercase.

The PostgreSQL data types are mapped to Uniface data types and packing codes by the Load Definitions utility. The data types in the following table are the internal PostgreSQL data types. In PostgreSQL, you can use more data types but they are synonyms for the internal types.

Table 1. Load Definitions Support for PostgreSQL Data Types  PostgreSQL Data Type  |  Supported by Load Definitions  |  Uniface Data Type |  Uniface Packing Code  
---|---|---|---  
Boolean  |  Yes  |  B  |  B   
Date |  Yes  |  D  |  D   
Time  |  Yes  |  T |  T  
Timestamp  |  Yes  |  E |  E  
Time with time zone |  No |  |    
Timestamp with time zone |  No |  |    
Int2 |  Yes  |  N |  I2  
Int4 |  Yes  |  N |  I4  
Int8 |  Yes  |  N |  I8  
Numeric |  Yes  |  N |  N, Nx, Nx.y  
Float4 |  Yes  |  F |  F4  
Float8 |  Yes  |  F |  F8  
Money |  Yes  |  N |  N19.2  
Varchar |  Yes  |  S |  VCx, VC*  
Text |  Yes  |  S |  VCx, VC*  
Bpchar |  Yes  |  S |  S, Cx  
Bytea |  Yes  |  R |  R  
All Array types |  No |  |    
All Composite types |  No |  |    
All Enumerated types |  No |  |    
All Geometric types |  No |  |    
All Network Address types |  No |  |    
All Pseudo types |  No |  |    
All Range types |  No |  |    
All Timespan types |  No |  |    
All User-defined types |  No |  |    
All Bit String types |  No |  |    
All Unknown types |  No |  |    
  
##  Relationships and Foreign Keys 

The Load Definitions utility for PostgreSQL does not load relationships and foreign keys.

**Related Information**  

[Load Definitions Utility](LoadDefs.md "The Load Definitions utility enables you to load database table definitions from the data dictionary of the selected DBMS into the Uniface model. This is useful when you are creating a uniface application that is designed to access an existing database.")

[Importing Data Definitions From a DBMS](LOADING_DATA_DICTIONARY_DEFINITIONS_FROM_A_DBMS.md "For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility.")