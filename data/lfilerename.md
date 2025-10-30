[📋 Table of Contents](../toc.md)

---

# lfilerename

Rename the specified file within the same directory, ignoring any file redirections in the assignment file. 

lfilerename FilePath, NewFileName

## Parameters

  * FilePathfile name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

  * NewFilePathnew file name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The lfilerename statement renames FilePath to NewFileName within the same directory, ignoring any file redirections in the assignment file. The file can be renamed in a ZIP archive.

## Specifying File Named

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names..

## Operation Failure

The operation lfilerename fails if FilePath:

  * Is not a file 

  * Does not exist

  * Is in use (locked)

  * Does not permit user-renaming due to insufficient authorization level

  * Has invalid syntax (for example, if it ends with a directory separator)

The operation also fails if the file NewFileName:

  * Already exists

  * Has invalid syntax (for example, if it ends with a directory separator)

## iSeries

On the iSeries, when you attempt to rename a file (that does not reside in the IFS) such that its extension is changed, this implies a move of a member to a different file. For example, the command lfilerename lib/aaa.ext1, bbb.ext2 will move member aaa from file ext1 to file ext2 and rename the member to bbb. This works only if file ext2 already exists and the process has appropriate access rights, because the statement lfilerename does not implicitly create files.

## Example: Renaming a File in the Same Directory

The following example renames the file test.txt in the directory sub1dir in the current directory to tested.txt:

     lfilerename "sub1dir/test.txt", "tested.txt"

or:

     lfilerename "[.sub1dir]test.txt;5", "tested.txt"

or (VMS-specific):

     lfilerename "[.sub1dir]test.txt", "tested.txt"

Table 2. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support   

**Related Information**  

Proc for File System Management