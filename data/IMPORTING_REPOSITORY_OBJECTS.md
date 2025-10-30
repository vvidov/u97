[📋 Table of Contents](../toc.md)

---

# Importing Data

Use the Import Utility to import Repository objects, preferences, or user data that has been exported from one Uniface environment to another.

## Before You Begin

You must have read permission for the files you import, and read and write permission for Repository entities to which Uniface writes during the import process. 

When you import definitions, you import a single export file containing Repository definitions in XML format. Uniface converts these definitions and adds them to the Repository stored in the DBMS that is accessed by the $IDF path. 

If you prefer to use the command line interface, use the /imp switch to run the Import Utility. 

  1. Choose Utilities ► Import. 

Alternatively

  2. In the File Name field, enter or select the file to import. 

  3. Enter or select the File Name.

This file must be a file exported from Uniface.

For more information, see Syntax of File and Directory Names.

  4. Click Import to start the import process.

  5. When import is complete. compile the imported definitions. 

If you export a subsystem and import it into an empty Repository, only modeled links and improper links appear in the Component Integration Editor. You must recompile to see all links.

**Related Information**  

[Data Export, Import, and Conversion](EXPORTING_AND_IMPORTING.md "Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands.")

[Exporting Repository Objects](Export_Repository_objects.md "You can export Repository objects using the Export Utility.")