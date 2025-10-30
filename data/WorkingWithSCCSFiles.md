[📋 Table of Contents](../toc.md)

---

# Working With Files in a Source Code Control System

Uniface enables you to work with SCCS-managed files, either directly in the SCCS itself or on files that you have retrieved from the project work area.

In the Source Code Control form, choose Scc manager or Options to work directly in the SCCS itself. Other menu choices work on the list of files displayed in the Source files. 

Some source code control systems do not support all actions, and some support them only partly. Some actions work only on files in a specific state. Note that:

  * Actions on multiple files apply to all selected files. You can select each file individually, or select all and deselect all using the button above the check boxes.

  * Actions working on a single file apply only to the currently selected file.

See your SCCS manual for details. 

The name of an SCCS action is usually mentioned by Uniface in message 6179 when the SCCI is busy processing it:

6179 - Calling Source Code Control System Action ...

  1. To retrieve files, see [Retrieving Files From a Source Code Control System](RetrievingFilesFromSCCS.md).

  2. To perform actions on retrieved files, see [Controlling Source Files in a Source Code Control System](ControllingSourceFilesInSCCS.md).

**Related Information**  

[Connecting to the Source Code Control System](ConnectingToSCCS.md)

[Exporting and Importing SCCS-Managed Files](ExportingAnImportingSourceFiles.md "If Uniface is configured to use an SCCS, you can access its functionality from Uniface editors used to define development object definitions. The most common actions are to export and check in files check out and import files.")

[SCCI Errors](SCCI_errors.md "The Uniface SCCI is an interface to your choice of source code control system \(SCCS\), it allows actions to be performed on sources without first checking the current state of the source.")