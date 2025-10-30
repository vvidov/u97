[📋 Table of Contents](../toc.md)

---

# New (Add file)

Add a new file to the SCCS project. 

The New  form is displayed when you choose Edit ► Add

## Fields

  * File namename of the file to be added. 

![Note icon](../images/note_icon.gif)Note:  The SCCI does not support creation of directories. You can use them, but you cannot create, rename, or delete them. Use the native manager of your SCCS to do this. 

  * Commentoptionally, enter comments about the file or files.

  * File type SCC autodetect, ASCII, or binary. The default is SCC autodetect.

  * Store only latest copyan SCCS-specific option. Some systems might allow files to be overwritten.

  * Check out immediately after addingan SCCS-specific option that may work differently, depending on how the SCCS has implemented the SCCAdd function. 

Some SCCSs automatically check out the newly added object (even if the option Check out immediately after adding is cleared), so a SCCCheckin function should be called. 

## Example: PVCS

PVCS does not automatically check out a newly added object. Calling the SCCCheckin function afterwards displays the following error: 

6177 - Calling Source Code Control System [Check in] failed. See message frame. 

The message frame contains the following information: 

SCCI Error reported: Microsoft SCCI. -15: Non specific error. 

The check in fails because the newly added object has not been checked out by default. For PVCS, the option Check out immediately after adding should be selected to prevent this error from occurring. After check in, two versions of the object will be available in PVCS: the initial revision that was added, and the new revision that was checked in.