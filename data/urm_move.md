[📋 Table of Contents](../toc.md)

---

# urm move

Move files from a source to target directory or zip file.

urm {Switches} copy Source{+ Source}{Destination} {Options}

## Switches and Parameters

See [urm](urm.md "Executable for the Uniface Resource Manager, a command line utility for creating and manipulating Uniface archive files and other resources, files and DBMS tables.")

## Options

Option |  Description  
---|---  
-silent |  Move files silently, without displaying messages.  
-noSubDir |  Do not process subdirectories  
-after=yyyymmdd {hhnnss} | today -before=yyyymmdd {hhnnss} | today |  Specify date of files The following separators are allowed: - (hyphen), / (slash), and : (colon).  ![Note icon](../images/note_icon.gif)Note: The date format differs from the date format in the /aft and /bef switches.  
  
## Example: Moving Objects

The following command moves the specified files in a directory, ignoring any subdirectories

     urm move C:\Dir\FIL*.fil C:\NewDir\FIL*.fil 	-nosubdir