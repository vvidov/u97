[📋 Table of Contents](../toc.md)

---

# Retrieving Files From a Source Code Control System

## Before You Begin

You must have configured Uniface to use a source code control system.

In the Source Code Control form, choose Scc manager or Options to work directly in the SCCS itself. Other menu choices work on the list of files displayed in the Source files. 

To retrieve files:

  1. Click Retrieve to open the Select Sources form.

A list of all known files is retrieved from the current project, with their state. This can take a while, depending on your SCCS. 

To sort the list by name or by state, by click the column header. 

  2. Select the check box for those files that you want to work on. 

These files are transferred to the Source Code Control form.

  3. When prompted, choose whether the selected files should be added to the current list or the list should be replaced. 

Duplicates are removed from the current list.

The name of a file in the list is relative to the project path. If the file is not on that path, the full file name is shown. 

  4. If required, choose Edit ► Rename to edit the file names.

![Caution icon](../images/caution_icon.jpg)Caution:

Normally you should _not_ do this. There is no check on the new file name and there is no guarantee that your SCCS or Uniface can handle the results.

This functionality is allowed because some SCCSs (such as PVCS) return an incorrect file name. Among other problems, this results in the wrong file name and location in the Get copy  action. 

**Related Information**  

[Controlling Source Files in a Source Code Control System](ControllingSourceFilesInSCCS.md)

[Connecting to the Source Code Control System](ConnectingToSCCS.md)

[Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")

Working With Files in a Source Code Control System

SCCI Errors