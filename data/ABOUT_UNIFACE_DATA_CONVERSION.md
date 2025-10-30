[📋 Table of Contents](../toc.md)

---

# Data Conversion

Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files. 

Uniface does not lose the rich definitions originally defined in the application model when converting data. The application model in Uniface contains a high-level, logical description of a database that is not affected by deployment decisions. The abstraction of the application model prevents loss of value. 

For example, it is possible to convert a complicated Sybase database to an Oracle database, without losing any of the richness of the original database definition. With the exception of any DBMS-specific programming that, by definition, would need porting to a new environment, the Uniface application will function identically. 

## Data types

All data types convert without problems, even if the target DBMS does not support certain features of the source DBMS. For example, if a segmented string field has been used in the source DBMS and the target DBMS does not support segmented strings, Uniface creates the equivalent of a segmented string in the target DBMS and assumes responsibility for managing that field. 

## Storage format

When creating a new table in the target DBMS, Uniface chooses the optimum storage format for each field in that table. In this way, it is possible to use all the functionality of the DBMS without compromising the definitions in the application model. For example, a date field in the application model can be mapped to the optimum storage formats for dates in every supported DBMS, thus ensuring optimum behavior in the DBMS with the data. Some DBMSs store the date as a fixed-length character string, others use a binary datetime format. In Uniface it does not matter how it is stored. 

**Subtopics**

  * Map Files  
A map file is an ASCII file containing instructions that describe how data is copied from existing entity and field definitions to new model definitions.
  * Converting and Copying Data  
Use the Convert Data Utility  to convert or copy data from a source DBMS or export file to a target, which can be another DBMS or an XML file. You can access the utility from the Uniface Development Environment. You can also access this functionality using the entitycopy or $ude Proc commands and the /cpy command-line switch.
  * Copying Data From One Machine and OS to Another  

  * Defining Map Files  
To create and edit map files you can use the Map File Utility. 
  * Using Map Files  
Typical situations for using map files occur when you need to restructure an entity by adding or removing fields, changing definitions, and so on. 

**Related Information**  

Convert Data Utility