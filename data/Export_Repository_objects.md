[📋 Table of Contents](../toc.md)

---

# Exporting Repository Objects

You can export Repository objects using the Export Utility. 

![Note icon](../images/note_icon.gif)Note: To export user data, use the Convert Data Utility; see [Converting and Copying Data](CONVERT_DATA.md "Use the Convert Data Utility to convert or copy data from a source DBMS or export file to a target, which can be another DBMS or an XML file. You can access the utility from the Uniface Development Environment. You can also access this functionality using the entitycopy or $ude Proc commands and the /cpy command-line switch."). To export preferences, see [Export and Import Preferences](exportAndImportPreferences.md "To export preferences or user data, use the /cpy command line switch.")

Exporting Repository objects is required during migration and when using a version control system. You may also need to export objects when exchanging data, creating test sets, or many other activities.

To export Repository objects using Proc, use the $ude Proc statement.

To export Repository objects from the Development Environment:

  1. Ensure that your assignment file settings use the paths and entities you need. 

When exporting, Uniface uses the definitions from the Repository entities it is accessing during the current session, which are stored in the DBMS accessed by the $IDF path. 

For example, you can create a directory named ExportFiles for your export files and point to this directory in your assignment file using the following assignment: 
         
         [FILES]
         *.xml C:\USYS\ExportFiles\*.xml

Uniface uses that directory when importing and exporting XML files. 

  2. Choose Utilities ► Export. 

  3. Select the objects to export.

Use retrieve profiles in specific fields to retrieve only selected objects for export or click Browse to select an object in the current field. Click Select All to enter the wildcard GOLD * in every field.

     * For components, choose either Uniface Components or Subsystems. 

If you export Uniface components, you can choose to Include signatures for the selected component. You can also include component templates or restrict the components to a particular type in the Scope field. 

If you export objects from Subsystems, you can indicate whether to Export Default Subsystem and Include Uniface Components. In the latter case you must enter a signature profile in the Signatures field to export Uniface implementations with the signatures. However, only relevant signatures from relevant subsystems are exported. A logical AND is performed between the signature profile and the subsystem profile. 

     * To export global objects, you must specify the Libraries containing the objects as well as the specific types of global object.

     * For menus, messages and help texts, glyphs, drag-and-drop formats, you must also specify the Language code

     * If you are managing repository objects using SCCI, select Use File Clustering Defaults  to export the files using the default names. (This option is only available if SCCI is enabled.)

  4. Enter or select the name of the export file. 

If you select an existing file, indicate whether you want to Append to the end of the file. 

  5. Set any other desired export parameters and click Export.

## What to Do Next

Once exported, you can import the file into another Uniface environment.

**Related Information**  

[Data Export, Import, and Conversion](EXPORTING_AND_IMPORTING.md "Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands.")

Importing Data