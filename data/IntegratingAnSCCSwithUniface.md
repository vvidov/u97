[📋 Table of Contents](../toc.md)

---

# Configuring Uniface to Use the Source Code System

When integrating a source code control system (SCCS) with Uniface, you need to configure Uniface to find the SCCS and its work area. You also need to define the how development object definitions are grouped in export files and the naming conventions for those files. 

## Before You Begin

Before doing so, ensure that the SCCS is installed. For more information, see [Installing and Configuring the Source Code Control System](InstallSCCI.md).

To configure Uniface to use the SCCS:

  1. Choose Utilities ► Preferences ► System. 

  2. Select Use Source Code Control System to enable the Source Code Control options.

  3. Set the SCC preferences as desired. 

For more information, see System Preferences.

  4. Click Clustering to display the Clustering Preferences form. 

  5. For each type of development object, specify the Clustering by option. 

This determines how objects are grouped in export files. Components, models, signatures, and startup shells are always exported as single objects. 

  6. Indicate whether component export files should include the signature (Include signature) and signature export files should include the component (Include component). 

  7. Specify a prefix (optional) and suffix to use in export file names using the Pre and Post fields. 

The Body of the file name is determined by the clustering option you selected.

You can use the Pre field to specify a directory that exists in the SCCS work area, for example templates\.

Note the following:

     * If your SCCS and operating system support file names that are case-sensitive, be aware that Uniface objects are all upper case. The prefix and suffix are used as entered.

     * Uniface does not check for valid characters in the Pre and Post fields, so you must ensure that you do not use characters that may have special meaning for the SCCS or operating system.

     * Avoid renaming Uniface export/import files or renaming objects in the SCCS. The SCCI uses the names as specified in the Clustering Preferences form to identify the objects for all SCCS actions.

**Related Information**  

Source Code Control in Uniface

Using a Source Code Control System in Uniface