[📋 Table of Contents](../toc.md)

---

# Edit Menu (Source Code Control)

Actions that are not supported by the SCCS are not available in the Edit menu. 

Menu option | Description  
---|---  
Scc Manager1 | Run the native SCCS manager  
Options1 | Run the native SCCS options form  
Get copy | Get a copy of the selected files from the SCCS and make them readable. (They are not available for modification until they are checked out.)  
Check out | Check out the selected files. The state changes to Checked out.  
Undo check out | Undo the checkout on the selected files. The state and SCCS behavior depend on the SCCS.  
Check in | Check in the selected files. The state and SCCS behavior depend on the SCCS.  
Difference12 | Compare the selected file with the most recently checked-in version and produce a report  
History1 | Display a history of the file (or filessome systems can show the history of multiple files.)  
Properties12 | Display the native SCCS properties of the selected file  
Status12 | Display the SCCIs known status values3  
Add | Add a new file to the project. A form is displayed that lets you choose the file and to set appropriate properties.   
Add from SCCS1 | Add an existing file from the SCCS. Starts a native SCCS form that enables you to choose a file that is already in the SCCS.  
Remove1 | Remove the selected files from the current project  
Rename12 | Rename the current file  
Import | Import selected files into the Repository  
  
____________________

1| This option might not be supported by all source code control systems.  
---|---  
2| Applies to a single selected file.  
---|---  
3| See the table SCCI status values  
---|---