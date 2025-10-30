[📋 Table of Contents](../toc.md)

---

# Proc for File System Management

Uniface provides Proc statements and functions for managing local files and directories

Table 1. Proc Statements for Local File Management Using Assignment File Redirections |  Ignoring Assignment File Redirections |  Description  
---|---|---  
[filebox](filebox.md "Displays a file selection box.") |  |  Displays a file selection box.   
[dircreate](dircreate.md "Create the specified directory in the working directory.") |  [ldircreate](ldircreate.md "Create the specified directory in the working directory, ignoring redirections in the assignment file.") |  Create the specified directory.   
[dirdelete](dirdelete.md "Delete the specified directory.") |  [ldirdelete](ldirdelete.md "Delete the specified directory.") |  Delete the specified directory.   
[dirrename](dirrename.md "Rename the specified directory.") |  [ldirrename](ldirrename.md "Rename the specified directory, ignoring redirections in the assignment file.") |  Rename the specified directory.   
[filecopy](filecopy.md "Copy the specified file to the target location.") |  [lfilecopy](lfilecopy.md "Copy the specified file to the target location, ignoring file redirections in the assignment file.") |  Copy the specified file to the target location.   
[filedelete](filedelete.md "Delete the specified file.") |  [lfiledelete](lfiledelete.md "Delete the specified file, ignoring file redirections in the assignment file.") |  Delete the specified file.   
[filedump](filedump.md "Copy the contents of the source object to the specified file.") |  [lfiledump](lfiledump.md "Copy the contents of the source object to the specified file on the local file system, ignoring file redirections that might occur in the assignment file.") |  Copy the contents of the source object to the specified file.  
[fileload](fileload.md "Copy the contents of the specified file into the specified field or variable.") |  [lfileload](lfileload.md "Copy the contents of the specified file into the target object, ignoring any file indirections in the assignment file.") |  Copy the contents of the specified file into the specified field or variable.   
[filemove](filemove.md "Move the specified file to the target location.") |  [lfilemove](lfilemove.md "Move the specified file to the target location, ignoring any file redirections in the assignment file.") |  Move the specified file to the target location  
[filerename](filerename.md "Rename the specified file within the same directory.") |  [lfilerename](lfilerename.md "Rename the specified file within the same directory, ignoring any file redirections in the assignment file.") |  Rename the specified file within the same directory.   
[flush](flush.md "Complete a file management transaction for the specified open zip archive or XML file, then close the file.") |  [lflush](lflush.md "Complete a file management transaction for the specified open zip archive or XML file, then close the file, ignoring any file redirections in the assignment file.") |  Complete a file management transaction for the specified open zip archive, then close the file.   
  
Table 2. Proc Functions for Local File Management Using Assignment File Redirections |  Ignoring Assignment File Redirections |  Description  
---|---|---  
 |  [$ldir](ldir.md "Return the name of the working directory.") |  Returns the name of the working directory.   
[$dirlist](dirlist.md "Return the contents of the specified directory.") |  [$ldirlist](ldirlist.md "Return the contents of the specified directory.") |  Returns the contents of the specified directory.   
[$fileexists](fileexists.md "Returns a value that indicates whether the specified file or directory exists.") |  [$lfileexists](lfileexists.md "Returns a value that indicates whether the specified file or directory exists.") |  Returns a value that indicates whether the specified file or directory exists.   
[$fileproperties](fileproperties.md "Return the properties of the specified file, directory, or zip archive, taking file redirections in the assignment file into account.") |  [$lfileproperties](lfileproperties.md "Return the properties of the specified file, directory, or zip archive, ignoring any file redirections in the assignment file.") |  Returns the properties of the specified file or directory.   

**Related Information**  

[Guidelines for Writing Platform-Independent Proc](GuidelinesForWritingPlatform_independentProc_Intro.md "To write Proc code that is independent of the underlying operating system, follow these guidelines when specifying files and directories.")

Syntax of File and Directory Names