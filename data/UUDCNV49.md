[📋 Table of Contents](../toc.md)

---

# Convert Data

Convert data from XML to a DBMS format, or from a DBMS format to another format (including XML). 

Ensure that you analyze the application model before converting your data. 

## Fields

  * [Source Data](SourceData.md "Select the source to use for data conversion.")

  * [From](FROM_CONVERT_DATA.md "Three-character identifier \(for example, DEF, SYB, or CIS\) for the path to the DBMS for the source entity, or the file format from which you want to the data to be converted.")

  * [To](TO_CONVERT_DATA.md "Three-character identifier \(for example, XML, DEF, SYB, or CIS\) for the path to the DBMS for the target entitiy, or the file format to which you want the data to be converted.")

  * [Supersede](Supercede.md "Indicate whether to overwrite existing occurrences with matching primary keys in the target DBMS.")

  * [Use Map File](USE_MAP_FILE.md "Specify whether to use a map file when converting data.")

  * [Use Database Translation Table](USE_TRANSLATION_TABLE.md "Enter or select the name of a database translation table to use for converting the data.")

## How to

[Converting and Copying Data](CONVERT_DATA.md "Use the Convert Data Utility to convert or copy data from a source DBMS or export file to a target, which can be another DBMS or an XML file. You can access the utility from the Uniface Development Environment. You can also access this functionality using the entitycopy or $ude Proc commands and the /cpy command-line switch.")

**Related Information**  

[Data Conversion](ABOUT_UNIFACE_DATA_CONVERSION.md "Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files.")