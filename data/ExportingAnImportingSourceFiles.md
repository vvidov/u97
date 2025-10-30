[📋 Table of Contents](../toc.md)

---

# Exporting and Importing SCCS-Managed Files

If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files. 

From any Uniface editor, choose Utilities ► Source Code Control. If there is no connection to the SCCS, or the project is not yet open, Manager is the only available menu option. Once the connection is made and the project is open, the other options are available for use. See [Connecting to the Source Code Control System](ConnectingToSCCS.md).

  1. To export Repository definitions to an SCCS:

     1. From any Uniface editor, choose Utilities ► Source Code Control, then one of the following options. The Export dialog box is started with the retrieve profile for the current object based on the clustering preferences. 

        * Exportexport objects without changing the status of the source file.

        * Export and check inexport existing objects and checking them into the SCCS.

        * Export new and check inexport new objects and check them into the SCCS. The Add is performed followed by the Check in action.

![Note icon](../images/note_icon.gif)Note: When exporting new objects to PVCS: In the New form, clear Check out immediately after adding off. Otherwise, PVCS will first create an initial version as a result of the Add action and then create another version for the check-in.

     2. If you are exporting a file for the first time, the New form is displayed, prompting you for details about the file(s) being added to the SCCS project. Select the properties appropriate to your SCCS.

     3. Click Export to export, then click OK.

  2. To import files from the SCCS, from any Uniface editor, choose Utilities ► Source Code Control, then one of the following options: 

     * Check out and importchecks out the file to get control of the source before importing the file. The Import form is automatically closed.

     * Get copy and importgets a read-only copy of the source. You cannot modify the source until you perform a check-out

The Version selection for Get Copy system preference, together with the functionality offered by your SCCS, determines whether you can get a copy of a specific version of an SCCS object. In all other cases, the last known version is copied to the work area.

![Note icon](../images/note_icon.gif)Note: The Import dialog box is started with the the file name filled in, based on the current object in the Uniface editor and the clustering preferences.

**Related Information**  

Working With Files in a Source Code Control System