[📋 Table of Contents](../toc.md)

---

# Select sources

Use the Select Sources form to choose the files you want to retrieve or update in your source file list. 

Files included in your source file list can be selected and manipulated using the actions on the Edit menu of the Source Code Control form.

## Fields

  * Statestate of the source file, either Free or Checked out.

    * freeavailable for check out. Depending on the SCCS, it is _not_ any of the following: invalid, deleted, checked out, checked out by other, checked out exclusively, multiple-checked out, or locked. 

    * in usedepending on the SCC, it is one of: checked out by other, checked out exclusively, or multiple-checked out. 

![Note icon](../images/note_icon.gif)Note: No action on a file is refused based on status information. If your SCCS supports checking in a file that is not checked out, there is nothing to stop that. 

  * Source namename of a file in the list is relative to the project path. If the file is not on that path, the full file name is shown. 

## How to

To retrieve files into the source file list on the Source Code Control form:

  1. Select the files you want to work on by clicking the select check box to the left of each file. 

  2. Click OK. 

You are prompted to choose whether the selected files should be added to the current list or should replace it. Duplicates are removed from the list. 

To sort the list by state or file name, click the column heading button.