[📋 Table of Contents](../toc.md)

---

# Load Definitions Utility  for SAP HANA

The Load Definitions utility is supported for SAP HANA databases.

##  Functionality 

The Load Definitions utility for SAP HANA loads the following objects into Uniface: 

  * Tables (not views) 
  * Columns
  * Indexes (primary key, unique index, normal index) 

For all columns an attempt is made to translate the data type. If this is not possible, a warning is issued. The Field is added to the Entity without Data Type and Field Interface properties defined, and processing continues to the next column. 

Relationships and foreign keys are not loaded. 

## Using the Utility

Before using the Load Definitions utility, add the connector to the [DRIVERS] and [PATHS] sections of your assignment file. For more information, see [Configuring Database Access](HAN_InstallConfig_05DF9EF59E59444A89825710427F95B4.html#concept_05DF9EF59E59444A89825710427F95B4__section_BAE0A88AB2DD4718B6EFDFBBC22F4DFD).

In the Development Environment, run the Load Definitions utility. For more information, see Importing Data Definitions From a DBMS.

After importing the definitions, edit the model to review and enhance the definition of the entities and fields, create relationships, and so on. For more information, see [Modeling the Application](Define_an_application_model.md "The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.").

## Entities

Uniface entities are derived from the SAP HANA row tables as defined in the SAP HANA system table. The name of the table is converted to uppercase in Uniface. If an entity with the same name already exists, Uniface does not overwrite it.

For all columns, an attempt is made to translate the data type. When this is not possible a warning is issued. The Field will be added to the Entity without Data Type and Field Interface. Processing will continue with the next column. Relationships and Foreign Keys are not loaded. 

## Indexes

Uniface indexes are derived from the SAPA HANA indexes.

  * A PRIMARY KEY index becomes the Uniface primary key.

  * A NOT NULL UNIQUE index becomes a Uniface candidate key.

  * A UNIQUE index becomes a Uniface candidate key.

  * All other indexes will become Uniface indexes. 

If there no primary key, a warning is generated. In this case you need to manually define a primary key for the entity in the application model. 

## Fields

Uniface fields are derived from the SAP HANA column definitions. The column names are converted to uppercase.

The SAP HANA data types are mapped to Uniface data types and packing codes by the Load Definitions utility. 

Table 1. Load Definitions Support for SAP HANA Data Types  SAP HANA Data Type  |  Supported by Load Definitions  |  Uniface Data Type |  Uniface Packing Code  
---|---|---|---  
ALPHANUM |  YES  |  S |  VCn  
BIGINT |  Yes  |  N |  I8  
BINARY |  Yes  |  R |  Rn  
BLOB |  Yes  |  R |  SR*  
|  Yes  |  B  |  B   
CHAR |  Yes  |  S |  Cn  
CLOB |  Yes  |  S |  SC*  
DATE |  Yes  |  D  |  D   
DECIMAL |  Yes  |  N |  Nx.y  
DOUBLE |  Yes  |  F |  F8  
FLOAT (<25) |  Yes  |  F |  F4  
FLOAT (>=25) |  Yes  |  F |  F8  
INTEGER |  Yes  |  N |  I4  
NCHAR |  Yes  |  S |  Wn  
NCLOB |  Yes  |  S |  SW*  
NVARCHAR |  Yes  |  S |  VWn  
REAL |  Yes  |  F |  F4  
SECONDDATE |  Yes  |  E |  E  
SMALLINT |  Yes  |  N |  I2  
TIME  |  Yes  |  T |  T  
TIMESTAMP  |  Yes  |  E |  E  
TINYINT |  Yes  |  N |  I1  
VARBINARY |  Yes  |  R |  VRn  
VARCHAR |  Yes  |  S |  VCn  
All Geometric types |  No |  |    
All Column Store Only types |  No |  |    
  
##  Relationships and Foreign Keys 

The Load Definitions utility for SAP HANA does not load relationships and foreign keys.

**Related Information**  

Load Definitions Utility

Importing Data Definitions From a DBMS