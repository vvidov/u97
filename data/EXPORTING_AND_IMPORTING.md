[📋 Table of Contents](../toc.md)

---

# Data Export, Import, and Conversion

Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands. 

In the runtime environment, you can export or import application data using the /cpy switch. It is also possible to build export and import functionality into a Uniface application using the entitycopy Proc statement.

In the development environment, you can export, import, and convert Repository definitions as well as user data. This functionality is available from both the Uniface Development Environment and the command line. In addition, you can create your own components for automating or customizing your development process using the $ude Proc statement. 

The ability to export, import, and convert Repository definitions can be useful when you need to:

  * Manage sources in a version control system

  * Exchange data between different developers

  * Prepare test sets for testing and debugging

  * Move data from one database to another, for example from MySQL to Oracle.

  * Migrate from one version of Uniface to another

Data is exported as well-formed XML and can be directly compressed into zip archives, which Uniface treats as directories.

Table 1. Uniface Utilities for Exporting, Importing, and Converting DataUtility | Purpose | UDE  | Command Line  | Proc   
---|---|---|---|---  
[Convert Data Utility](Convert_Data_utility.md "The Convert Data Utility enables you to convert data between all supported DBMS formats as well as converting to and from Uniface export files.") | Export user data to an XML file Convert data from one format to another, whether DBMS or XML file | Utilities ► Deployment ► Convert Data | [/cpy](cpy.md "Copy data from one DBMS to another.") | [entitycopy](entitycopy.md "Copy data from one DBMS or file to another.") [$ude copy](ude_copy.md "Copy or convert data from one format to another.")  
Export Utility | Export Repository definitions to an XML file | Utilities ► Export |  | [$ude export](ude_export.md "Export data from the Repository.")  
Import Utility | Import Repository definitions or user data from an export file | Utilities ► Import | /imp | [entitycopy](entitycopy.md "Copy data from one DBMS or file to another.") [$ude import](ude_import.md "Import data into the Repository")  
  
**Subtopics**

  * [Export File Format](exportFileFormat.md)  
Uniface exports data as well-formed, well-defined XML in which objects that have aggregation relationships are nested. By default, the data is exported to files with an .xml extension, which can optionally be compressed into a zip archive to reduce the size. A Uniface DTD describing the export file format is provided. 
  * Zip Files  
Zip files (or archives) contain one or more files that have been compressed or stored using the zip file format. Uniface supports the use of zip files for export, import, data conversion, file handling, compilation, and assignment redirection.
  * Exporting Repository Objects  
You can export Repository objects using the Export Utility. 
  * [Export and Import Preferences](exportAndImportPreferences.md)  
To export preferences or user data, use the /cpy command line switch. 
  * Importing Data  
Use the Import Utility to import Repository objects, preferences, or user data that has been exported from one Uniface environment to another.
  * [Data Conversion](ABOUT_UNIFACE_DATA_CONVERSION.md)  
Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files.