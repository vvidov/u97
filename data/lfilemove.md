[📋 Table of Contents](../toc.md)

---

# lfilemove

Move the specified file to the target location, ignoring any file redirections in the assignment file. 

lfilemove FilePath, DirPath | NewFilePath

## Parameters

  * FilePathfile name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

  * NewFilePathnew file name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

  * DirPathdirectory name, optionally preceded by the path to the directory. Must end with a directory separator.

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The lfilemove statement moves the specified file FilePath to the target location, ignoring any file redirections in the assignment file. You can simply move the file by specifying DirPath or move and rename the file by specifying NewFilePath. The file to be moved can be located within a ZIP archive and moved to a different directory in the same archive, to a different ZIP archive, or to a local directory.

To rename a file without moving it, use lfilerename.

## Specifying Parameters

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names.

## Operation Failure

The lfilemove operation fails if FilePath:

  * Is not a file 

  * Does not exist

  * Is in use (locked)

  * Does not permit user-deletion (after move) due to insufficient authorization level

  * Has invalid syntax

The operation also fails if the directory part of DirPath or NewFilePath:

  * Does not exist

  * Does not permit user-writing due to insufficient authorization level

  * Has invalid syntax

The operation also fails if the file NewFilePath:

  * Already exists

  * Has invalid syntax

## Moving From and To Zip Files and Across Platforms

If the the specified file FilePath is located in a ZIP archive, it can be moved to different directory in the same archive, to another ZIP archive, or to a directory on the file system.

When moving files to or from zip archives, or across operating systems or media, Uniface handles text files differently than binary files. It copies binary files as-is, but it automatically adjusts text file attributes so that EOL characters and optional character set conversions match the platform. This may result in changes in the file size, making it appear that source and target files are not the same. 

You can define the files to be treated as text files, or switch off automatic cross-platform text file handling using the $TEXT_FILE_EXTENSIONS assignment setting.

## iSeries

On the iSeries, the particular move command that is used depends on the following circumstances:

  * When both the source and the destination use the IFS prefix, or when both do _not_ use the IFS prefix, the MOVE command is used

  * When the source has the IFS prefix, but the destination does not, then CPYFRMSTMF is used. If the copy finishes successfully, the source file is deleted; if the delete fails (for example, due to lack of authorization), the copy is undone, and $procerror -13 is returned. The file (indicated by its extension), into which the member is to be moved, must already exist; lfilemove does not implicitly create files.

  * When the destination has the IFS prefix, but the source does not, then CPYTOSTMF is used.

## Example: Moving a File to Another Directory

The following example moves the file test.txt, from the directory sub1dir in the current directory, to the directory sub2dir in sub1dir:

     lfilemove "sub1dir\test.txt", "sub1dir\sub2dir\"

or

     lfilemove "[.sub1dir]test.txt", "[.sub1dir.sub2dir]"

Note that it is the presence of the directory separator at the end of the second argument that determines that this is only a move to another directory, _not_ a move combined with a file rename.

## Example: Moving and Renaming a File 

The following example moves the file test1.txt from the current directory to the directory sub2dir, renaming the file to text.txt:

     lfilemove ".\test1.txt", ".\sub2dir\text.txt"

Note that it is the absence of a directory separator at the end of the second argument that determines that this is a move to another directory, _combined_ with a file rename.

Table 2. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support   

**Related Information**  

Proc for File System Management

Zip Files

lfilerename

[$TEXT_FILE_EXTENSIONS](TEXT_FILE_EXTENSIONS.md "Specify the file extensions that are treated as text files, rather than binary files.")