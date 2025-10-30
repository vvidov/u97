[📋 Table of Contents](../toc.md)

---

# Migrate String Fields to Support Unicode

During Repository migration, Uniface 8 fields with data type Special String are converted to data type String. If these migrated fields are to contain Unicode characters, you need to convert them from the C packing code to the W packing code. If you are not going to use Unicode in Uniface 9, or if you are going to create only new tables using Unicode, you do not need to perform this procedure. 

## Before You Begin

Before performing this procedure, migrate the repository. See [Migrating the Repository](MigrateRepository.md "Uniface provides a migration utility for migrating the Repository from Uniface 8 to 9.").

Packing code W has been introduced in Uniface 9 specifically for packing Unicode characters. Uniface 8 does not have packing code W, so to allow string fields to contain Unicode characters in Uniface 9, you must change the packing code for these fields from C to W, and you must re-create the tables containing these fields in your database.

To migrate C string fields to W string fields:

  1. Make a backup of your database.

  2. In Uniface 8, analyze the model (entities) containing the data you wish to convert.

Fix any major problems that occur, as reported in the Message Frame.

  3. Export all or part of the database to one or more XML files using the Convert Data Utility or the /cpy command line switch. 

![Note icon](../images/note_icon.gif)Note: You only need to export those entities containing fields that will be used for Unicode, but you can, of course, export all entities.

The utility creates one XML file for each entity that you want to export, so if you have hundreds of entities to convert, the /cpy switch is preferable. 

With /cpy, you can use wildcards in the source parameter (entity and model), and you can specify that you want to append data to an existing export file, for example:
         
         /cpy def:ent*.mymodel xml:first.xml
         /cpy /apf def:more*.mymodel xml:first.xml
         /cpy def:ent*.salesmodel xml:second.xml
         ...

  4. Copy the XML files to your Uniface 9 environment.

  5. In Development Environment, modify the field definitions for those fields that will be used for Unicode, changing the field interface definition to use packing code W instead of C.

  6. Analyze the model containing the applicable entities to update the entity descriptors in the runtime Repository.

  7. Drop the old database tables that correspond to the applicable entities.

  8. Import the XML files into the Uniface 9 database using the Convert Data Utility or the /cpy command line switch. 

Alternatively, you can create a component that uses the new Uniface 9 $ude "copy" Proc function or entitycopy Proc statement. 

In all cases, you must use the mapping feature to ensure that the Uniface 9 entity descriptors are used. If you do not, the import process will use the entity descriptors in the source XML file, which are for the old Uniface 8 entities, instead of using the entity descriptors in the Uniface 9 Repository.

For example, if you use /cpy, you might specify the following:
         
         /cpy xml:first.xml def: #
         /cpy xml:second.xml def: #

where:

     * def is the path for the target DBMS. The names of the entities and fields are taken from the source XML file.

     * # signifies that you want mapping functionality. You do not actually need to use a map file if the only thing you are doing is changing the packing code from C to W. 

**Related Information**  

[Data Export, Import, and Conversion](EXPORTING_AND_IMPORTING.md "Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands.")

Wide Character Packing Code (W)

[Field Interface Definitions](fieldInterfaceDefinitions.md "In field interface definitions, you can specify the data types, packing codes, variable-length techniques, and shorthand codes.")