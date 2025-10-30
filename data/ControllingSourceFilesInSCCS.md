[📋 Table of Contents](../toc.md)

---

# Controlling Source Files in a Source Code Control System

To perform actions on files after you have retrieved them:

  * In the Source Code Control form, choose the desired action from the Edit menu. 

  * In a Uniface editor, choose Utilities ► Source Code Control and choose the desired action from the menu.

The response depends on the SCCS you are using. 

Table 1. Source Code Control ActionsAction | Works on Multiple Files  | Description  
---|---|---  
Get copy | Y | The SCCS copies files to the work area. Some SCCSs already have their files there, others need to translate them first to a usable format. The state of the file is not changed. The system preference Version selection for Get Copy, and the functionality offered by your SCCS, affects your ability to get a copy of a specific version of an SCCS object.  In all other cases, the last known version is copied to the work area.  
Check out | Y | The SCCS checks out the selected files. The state for each file changes to Checked out, so each is available for you to change.  
Undo check out | Y | The SCCS undoes the check-out on the selected files. The state of the files afterwards depends on the SCCS.  
Check in | Y | The SCCS checks the files in. Depending on the SCCS, this action could include copying them to another location. The original file could be left where it was, removed, made read-only, and/or translated to an unreadable version. A checked-in file is no longer available for you to change.  
Difference | N | If the SCCS supports Difference, it compares the current file with the most recently checked-in version (if it exists) and produces a report. Uniface always uses the options work case sensitive, ignore white space, and normal diff.  
History | Multiple file action (PVCS) or single file action in some other SCCSs. | If the SCCS supports History, it displays a form or produces a history report. If you choose History from the menu, and then perform a Get action, an import is not necessarily performed automatically afterwards, so you might need to perform an import yourself if that was your intention.  
Properties | N | If the SCCS supports Properties, it displays a properties dialog. The states displayed here are specific to the SCCS, so they can differ from the terminology used in the Source Code Control form.  
Status | N | Displays the Status dialog showing the known status property values of the file. A value of 0 means False, and 1 means True. No action on a file is refused by Uniface based on status information. If your SCCS supports checking in a file that is not checked out, there is nothing to stop that.  
Add |  | Displays the New form. Browse for or enter a file name, select the appropriate properties, and click Close. The Add call to the SCCS adds a new file to the project. The SCCI does not support creation of directories. You can use them, but you cannot create, rename, or delete them. Use the native manager of your SCCS to do this. In Synergy, Add always checks out the file, ignoring the Check out immediately after adding option.  
Add from SCCS |  | Starts a native SCCS form that enables you to select or enter a source that is already known and controlled by the SCCS to add to the current project.  
Remove | Y | Removes (deletes) the selected file(s) from the current project, if the user approves the deletion.  
Rename | N | Starts the Edit dialog for entry of the new file name, then calls the SCCS to rename the file. The consequences of changing the path of the file depends on the SCCS. The Uniface SCCI cannot manage directories.  
Import | Y | This is not a Uniface SCCI action. It imports all selected files. If any file fails the import, it remains selected. The other files remain deselected.  

**Related Information**  

Retrieving Files From a Source Code Control System

[Connecting to the Source Code Control System](ConnectingToSCCS.md)

Exporting and Importing SCCS-Managed Files

Working With Files in a Source Code Control System

SCCI Errors