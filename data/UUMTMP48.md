[📋 Table of Contents](../toc.md)

---

# Migrate Repository Utility

Migrate Uniface Repository definitions from Uniface 8 or previous versions of Uniface 9 to the current version. 

The Migrate Repository Utility performs the following actions, or phases:

Table 1. Migration Phases Phase |  Description  
---|---  
PHASE 1 - [Migrate Fields](migrateFields.md "When migrating field definitions, Special Strings are converted to Strings. The setting Action on field syntax \(both template and shorthand\) and widget properties determines how field definitions \(in models, components, and templates\) are set when migrating Special Strings to Strings.") |  Migrates Uniface 8 fields with data type Special String to data type String. You can choose whether to continue with Uniface 8 behavior or change to Uniface 9 behavior. For more information, see [Uniface 9.1: Changes in Default Behavior of String Data Type](U9101StringDataTypeChanges.md "The Special String data type for fields is discontinued in Uniface 9.1 because the String data type now offers the functionality of both Uniface 8 Strings and Special Strings. The default behavior of a Uniface 9 string field is different from that of a Uniface 8 string, so it is possible that your application might behave differently.")..  
PHASE 2 - [Migrate Component Templates](migrateComponentTemplates.md "The Migrate Repository Utility migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates. There are no options.") |  Migrates Uniface 8 component templates, which are untyped, to Uniface 9 typed component templates, one for each different component type that uses a given template.   
PHASE 3 - [Migrate Static Server Pages (USPs)](migrateServerPages.md "The web layout of server pages can be stored in the Repository definition of the server page, or externally as .hts files.") |  Determines how to generate a layout for Uniface 8 USPs, which have no internal layout because the layout is maintained in skeleton files.  
PHASE 4 - Migrate HTML Properties |  Removes outdated HTML properties from modeled entities and from modeled and non-modeled component entities.  
PHASE 5 - [Migrate Dynamic Server Page Properties](setInitialDspWidgetType.md "You can choose how the default values for the dynamic server page widget type and properties are set in field definitions in application models and templates.") |  Sets the initial values for DSP widget types and widget properties in the field definitions of application models and field templates.  
PHASE 6 - [Migrate Component Window Properties](migrateComponentWindowProperties.md "Migrate the HISTORY property to new properties that provide better control over how layout information is stored.") |  Migrates the HISTORY window property to the Keep Layout State and Layout State Storage properties.  
PHASE 7 - [Update Meta Dictionary](upgradeMetaDictionary.md "Uniface 8 meta dictionary definitions are not compatible with Uniface 9. If you have customized Uniface 8 meta definitions, you will need to re-implement them in Uniface 9. You can choose to have Uniface import the meta dictionary during migration, or do it yourself at a later time.") |  Overwrites Uniface 8 meta dictionary definitions with Uniface 9 definitions. You can choose whether Uniface does this during migration, or that you do this manually at a later time.  
  
You can set migration options to determine how Uniface handles migration of special strings and server pages.

![Note icon](../images/note_icon.gif)Note: The source of the Migrate Repository Utility is provided (uumtmp48.xml in the misc directory of your Uniface 9 installation) so you can make additional changes to your Repository to correct any unwanted default behavior.

## Fields

  * Create log filechoose whether the Migrate Repository Utility should record its activity to a log file.

  * File Nameenter a name for the log file, or click >> to open a browse form.

  * Separator Stringenter a single character to be used as a separator character between fields of each log record.

## How to

[Migrating to Uniface 9](MigrateFromUniface8toUniface9.md "Uniface provides a customizable utility for migrating the Repository from Uniface 8 to 9.").

**Related Information**  

What's New in Uniface 9