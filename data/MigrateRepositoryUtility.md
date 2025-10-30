[📋 Table of Contents](../toc.md)

---

# Migrate Repository Utility

The Migrate Repository Utility enables you to migrate Uniface 8 Repository definitions to Uniface 9. It is started automatically when you import XML or TRX files that have been exported from Uniface 8. You can also start it manually. 

The Migrate Repository Utility performs the following actions:

  1. Migrates Uniface 8 fields with data type Special String to data type String. 

  2. Migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates, one for each different component type that uses a given template. 

  3. Migrates server pages according to the options you specify.

  4. Removes outdated HTML properties from modeled entities and from modeled and non-modeled component entities.

  5. If the History window property is set, the component is migrated to have the following properties: Keep Layout State is selected. Layout State Storage is set to the same value as the History property (LAYOUTSTORAGE=%%HISTORY%%%). For Grid widgets, Layout State Storage is set to true. 

  6. If the Uniface 8 export file contains Uniface meta dictionary definitions, it imports the umeta.xml file containing the Uniface 9 meta dictionary.

You can set migration options to determine how Uniface handles migration of special strings and server pages.

Table 1. Migration Phases Phase |  Description  
---|---  
PHASE 1 - [Migrate Fields](migrateFields.md "When migrating field definitions, Special Strings are converted to Strings. The setting Action on field syntax \(both template and shorthand\) and widget properties determines how field definitions \(in models, components, and templates\) are set when migrating Special Strings to Strings.") |  Migrates Uniface 8 fields with data type Special String to data type String. You can choose whether to continue with Uniface 8 behavior or change to Uniface 9 behavior. For more information, see Uniface 9.1: Changes in Default Behavior of String Data Type..  
PHASE 2 - [Migrate Component Templates](migrateComponentTemplates.md "The Migrate Repository Utility migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates. There are no options.") |  Migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates, one for each different component type that uses a given template.   
PHASE 3 - Migrate Static Server Pages (USPs) |  Determines how to generate a layout for Uniface 8 USPs, which have no internal layout because the layout is maintained in skeleton files.  
PHASE 4 - Migrate HTML Properties |  Removes outdated HTML properties from modeled entities and from modeled and non-modeled component entities.  
PHASE 5 - Migrate Dynamic Server Page Properties |  Sets the initial values for DSP widget types and widget properties in the field definitions of application models and field templates.  
PHASE 6 - [Migrate Component Window Properties](migrateComponentWindowProperties.md "Migrate the HISTORY property to new properties that provide better control over how layout information is stored.") |  Migrates the HISTORY window property to the Keep Layout State and Layout State Storage properties.  
PHASE 7 - Update Meta Dictionary |  Overwrites Uniface 8 meta dictionary definitions with Uniface 9 definitions. You can choose whether Uniface does this during migration, or that you do this manually at a later time.  
  
![Note icon](../images/note_icon.gif)Note: The source file of the Migrate Repository Utility is provided as uumtmp48.xml in the \misc directory of the Uniface 9 installation. You can optionally modify and recompile the source file to make your own changes to the Repository to correct any unwanted default behavior.

**Subtopics**

  * [Migrate Fields](migrateFields.md)  
When migrating field definitions, Special Strings are converted to Strings. The setting Action on field syntax (both template and shorthand) and widget properties determines how field definitions (in models, components, and templates) are set when migrating Special Strings to Strings.
  * [Migrate Component Templates](migrateComponentTemplates.md)  
The Migrate Repository Utility migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates. There are no options.
  * Migrate Static Server Pages (USPs)  
The web layout of server pages can be stored in the Repository definition of the server page, or externally as .hts files. 
  * Migrate Dynamic Server Page Properties  
You can choose how the default values for the dynamic server page widget type and properties are set in field definitions in application models and templates. 
  * [Migrate Component Window Properties](migrateComponentWindowProperties.md)  
Migrate the HISTORY property to new properties that provide better control over how layout information is stored.
  * Update Meta Dictionary  
Uniface 8 meta dictionary definitions are not compatible with Uniface 9. If you have customized Uniface 8 meta definitions, you will need to re-implement them in Uniface 9. You can choose to have Uniface import the meta dictionary during migration, or do it yourself at a later time.

**Related Information**  

Migrating the Repository