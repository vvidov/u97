[📋 Table of Contents](../toc.md)

---

# Migrating to Uniface 9

Uniface provides a customizable utility for migrating the Repository from Uniface 8 to 9\. 

## Before You Begin

It is not possible to migrate from a Uniface 7 environment directly to Uniface 9; you must first migrate from Uniface 7 to Uniface 8.3 or 8.4, then migrate from Uniface 8 to 9.

If you are already using Uniface 9 and are upgrading to a more current release, see Upgrading From a Previous Release of Uniface 9

For hardware requirements and platform availability, consult the readme.htm file.

Uniface provides a customizable utility for migrating the Repository from Uniface 8 to 9. You can optionally modify and recompile the source file to make your own changes to your Repository to correct any unwanted default behavior. The source file of this utility is provided as uumtmp48.xml in the uniface\misc directory of the Uniface 9 installation.

To migrate to Uniface 9.4:

  1. Review the differences between Uniface 8 and Uniface 9.4. For more information, see What's New in Uniface 9..

  2. Prepare the development and deployment platforms by installing and configuring all required software, databases, and patches. For more information, see Prepare to Migrate.

  3. Migrate the Repository and server page skeletons. For more information, see Migrating the Repository.

  4. If necessary, migrate Uniface 8 user data to support Unicode. For more information, see Migrate String Fields to Support Unicode.

  5. If you have user-defined translation tables that need to be used with Uniface 9, add a Meta_Variant definition and recompile them. For more information, see Migrate Translation Tables.

**Subtopics**

  * Prepare to Migrate  
Prepare the development and deployment platforms by installing and configuring all required software, databases, and patches. 
  * Migrating the Repository  
Uniface provides a migration utility for migrating the Repository from Uniface 8 to 9. 
  * Migrate String Fields to Support Unicode  
During Repository migration, Uniface 8 fields with data type Special String are converted to data type String. If these migrated fields are to contain Unicode characters, you need to convert them from the C packing code to the W packing code. If you are not going to use Unicode in Uniface 9, or if you are going to create only new tables using Unicode, you do not need to perform this procedure. 
  * Update Web Applications for Web Security Enhancements  
The WRD 5.1 introduces web security enhancements that may require updates to your existing web applications, especially if you use cookies.
  * Migrate Translation Tables  
To use user-defined translation tables from earlier Uniface versions with Uniface 9, they must include a meta_Variant definition and be recompiled to ensure that definitions are correctly mapped to Unicode.

**Related Information**  

Migrate Repository Utility