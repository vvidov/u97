[📋 Table of Contents](../toc.md)

---

# Migrating the Repository

Uniface provides a migration utility for migrating the Repository from Uniface 8 to 9. 

The source file of the migration utility is provided as uumtmp48.xml in the \misc directory of the Uniface 9 installation, so you can make additional changes to your Repository to correct any unwanted default behavior.

The following procedure is for the default migration utility. For more information, see [Migrate Repository Utility](MigrateRepositoryUtility.md "The Migrate Repository Utility enables you to migrate Uniface 8 Repository definitions to Uniface 9. It is started automatically when you import XML or TRX files that have been exported from Uniface 8. You can also start it manually."). To migrate the Repository:

  1. Export the existing Repository from Uniface 8.3 or 8.4 to TRX or XML format.

  2. Copy the export file to the Uniface 9 working directory, as well as the skeleton files of any server pages being migrated.

You can use assignment file redirections to locate your skeleton files in directories other than your default Uniface 9 working directory.

  3. Ensure that the server pages and their skeleton files have the same names.

For example, a server page MY_WEBFORM (file name my_webform.usp) should have a corresponding HTML skeleton file named my_webform.hts.

  4. Start Uniface 9 and import the Uniface 8 export file into Uniface 9. 

If the Import Utility detects Repository objects that need to be migrated, it displays a dialog box when you click Close. 

  5. Choose whether to run the Migrate Repository Utility directly after import, or to exit the Import Utility without migrating yet.

To start the Migrate Repository Utility manually, choose Go To ► Administration ► Migrate Repository. 

  6. Set the migration options to determine how Uniface handles migration of special strings and server pages, and click Migrate. 

Table 1. Migration Phases Phase |  Description  
---|---  
PHASE 1 - [Migrate Fields](migrateFields.md "When migrating field definitions, Special Strings are converted to Strings. The setting Action on field syntax \(both template and shorthand\) and widget properties determines how field definitions \(in models, components, and templates\) are set when migrating Special Strings to Strings.") |  Migrates Uniface 8 fields with data type Special String to data type String. You can choose whether to continue with Uniface 8 behavior or change to Uniface 9 behavior. For more information, see Uniface 9.1: Changes in Default Behavior of String Data Type..  
PHASE 2 - [Migrate Component Templates](migrateComponentTemplates.md "The Migrate Repository Utility migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates. There are no options.") |  Migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates, one for each different component type that uses a given template.   
PHASE 3 - Migrate Static Server Pages (USPs) |  Determines how to generate a layout for Uniface 8 USPs, which have no internal layout because the layout is maintained in skeleton files.  
PHASE 4 - Migrate HTML Properties |  Removes outdated HTML properties from modeled entities and from modeled and non-modeled component entities.  
PHASE 5 - Migrate Dynamic Server Page Properties |  Sets the initial values for DSP widget types and widget properties in the field definitions of application models and field templates.  
PHASE 6 - [Migrate Component Window Properties](migrateComponentWindowProperties.md "Migrate the HISTORY property to new properties that provide better control over how layout information is stored.") |  Migrates the HISTORY window property to the Keep Layout State and Layout State Storage properties.  
PHASE 7 - Update Meta Dictionary |  Overwrites Uniface 8 meta dictionary definitions with Uniface 9 definitions. You can choose whether Uniface does this during migration, or that you do this manually at a later time.  
  
The following simple example shows the Migrate Repository Utility's output to the message frame: 
         
         = Migrate repository. Start time [13-apr-06 14:43:11]
         = Start action [Migrate fields: Handle Special String to String conversion]
           - Field 'FLD5.ENT1.EDSMODEL': Data Type changed from Special String to String.
           - Field 'FLD6.ENT1.EDSMODEL': Data Type changed from Special String to String.
         = End action [Migrate fields: Handle Special String to String conversion]
           Modifications: 2, warnings: 0, errors: 0
         = Start action [Migrate component templates: Handle untyped templates]
           - EDSX1_COMP_TPL: Component Template duplicated to EDSX1_COMP_TPL_2.
           - EDSR1: Component reassigned to Component Template EDSX1_COMP_TPL_2.
         = End action [Migrate component templates: Handle untyped templates]
           Modifications: 2, warnings: 0, errors: 0
         = Start action [Migrate server pages: Handle missing layouts]
           - EDSSERVERPAGE: HTML Skeleton file imported.
           - EDSUSP: Failed to import HTML skeleton file (-4).
           - EDSUSP: Server Page layout generated.
           - ENT4USP: HTML Skeleton file imported.
         = End action [Migrate server pages: Handle missing layouts]
           Modifications: 3, warnings: 1, errors: 0
         = Migrate repository. End time [13-apr-06 14:43:13]

  7. If the utility generates conflicts, warnings, or errors, resolve these.

  8. If you have modified Uniface 8 defaults in udefault.trx, modify the corresponding records in udefault.xml.

The Uniface 9 defaults (udefault.xml) are different from Uniface 8\. HTML header information has changed and new defaults have been added for the new DSP component type.

  9. If you have applications that use the Uniface 8 Repository meta definitions, load umeta.xml and update your applications to use the Uniface 9 Repository.

The following changes have been made in the Uniface 9 Meta Dictionary: 

     * New entity UDIAGRAM for the model diagrams.

     * Two new fields for DPS widget type and properties in UCFIELD, UXFIELD, and UTPLFLD

     * Repository fields used for filenames are now Unicode-enabled and are located in the variable-length part of the entity definition.

     * Special String fields have been changed to String. For those String fields used for Unicode, the packing code has been changed from C to W, and they are located in the variable-length part of the entity definition.

![Note icon](../images/note_icon.gif)Note: There are no changes to logical field names in the Repository, so if your applications that use the Repository refer to the same field names, you might be able to simply recompile your Uniface 8 applications using the Uniface 9 Meta Dictionary. 

  10. Optionally, if you have Uniface 9 USPs that use external layouts, clear the server page property Use internal layout storage to delete the internal layout. 

USPs created with Uniface 9 prior to Uniface 9.4 always have an internal layout. However, it was possible to manually create external layouts and use them at runtime using the $SEARCH_SKELETON assignment. 

When Use internal layout storage is set to False, the internal layout is discarded. If you subsequently change it back to True, Uniface will generate a new layout from the defaults, and you will have to insert the component structure into the layout. For more information, see [Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")..

  11. If you are upgrading from previous versions of Uniface 9, run the Migrate Repository Utility to fill in missing defaults for DSPs.

**Related Information**  

[Data Export, Import, and Conversion](EXPORTING_AND_IMPORTING.md "Exporting, importing, and data conversion are all processes that copy data from one format to anotherfrom DBMS to file, file to DBMS, DBMS to DBMS, or file to file. Uniface provides export, import, and data conversion functionality that is available from the Uniface Development Environment, the command line, and Proc commands.")