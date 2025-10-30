[📋 Table of Contents](../toc.md)

---

# Convert Data Utility

The Convert Data Utility enables you to convert data between all supported DBMS formats as well as converting to and from Uniface export files. 

You can convert data in individual entities or you can use a map file to process multiple entities and convert data using field mapping. The utility can be accessed from the Uniface Development Environment. The functionality is also available using the command line switch /cpy, and in Proc using $ude or entitycopy.

Use the Convert Data Utility if you change the database used for the application database or the Repository. When converting between two different DBMSs, it is recommended that you convert from the source DBMS into XML, and then from XML to the target DBMS. 

The Convert Data Utility uses entity descriptors created by analyzing the application model. These are stored in the ULANA.DICT, USYSANA.TEXT entities of the Repository and in the file usysdesc.dsc. When using the Convert Data Utility, it is therefore important that you first analyze the application model to update ULANA and USYSANA.

**Related Information**  

[Data Conversion](ABOUT_UNIFACE_DATA_CONVERSION.md "Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files.")

Map Files

/cpy

entitycopy

[$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.")