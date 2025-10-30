[📋 Table of Contents](../toc.md)

---

# Converting and Copying Data

Use the Convert Data Utility  to convert or copy data from a source DBMS or export file to a target, which can be another DBMS or an XML file. You can access the utility from the Uniface Development Environment. You can also access this functionality using the entitycopy or $ude Proc commands and the /cpy command-line switch.

  * When converting Repository object definitions, ensure that you analyze the application model and update USYSANA before converting data. 

  * When converting between two different DBMSs, it is recommended that you convert from the source DBMS into XML, and then from XML to the target DBMS. 

  * If you need to make changes in the data being converted, such as splitting or merging fields, use map files to specify how this is done. 

To convert or copy data from a source file or DBMS:

  1. In the Uniface Development Environment, choose Tools ► Convert Data.

  2. In the Source Data field, select the type of data source. 

     * FileSpecify the file name and location. For more details, see Syntax of File and Directory Names.

     * Model/EntitySpecify the name of the source application model and entity. 

  3. In the From field, select the file format from which you want to convert the data.

  4. In the To field, specify the target format, which can be an XML file or a DBMS path.

![Note icon](../images/note_icon.gif)Note: Although TRX files can be specified as source files, they cannot be used as targets in Uniface 9.

  5. Specify any additional options.

     * Supersede

     * Use Map File

     * Use Database Translation Table

  6. Click Convert.

**Related Information**  

[Data Conversion](ABOUT_UNIFACE_DATA_CONVERSION.md "Uniface enables you to convert data in an entity from one DBMS to another. You can copy data from machine to machine, and from DBMS to DBMS. Using the Convert Data Utility you can convert data between all supported DBMS formats, as well as converting to and from Uniface export files.")

Convert Data Utility

Update Descriptors (ULANA and USYSANA)

Copying Data From One Machine and OS to Another