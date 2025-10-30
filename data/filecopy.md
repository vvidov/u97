[📋 Table of Contents](../toc.md)

---

# filecopy

Copy the specified file to the target location. 

filecopy FilePath, DirPath | NewFilePath

## Parameters

  * FilePathfile name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

  * NewFilePathnew file name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

  * DirPathdirectory name, optionally preceded by the path to the directory. Must end with a directory separator 

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The filecopy statement copies the specified file FilePath to the target location, either to DirPath or to NewFilePath, taking any file redirections in the assignment file into account. 

If DirPath is specified (that is, the path ends with a directory separator), the file FilePath is copied to the directory DirPath using the same file name.

If NewFilePath is specified, the specified file is copied to the directory name and file name supplied in NewFilePath.

If the the specified file FilePath is located in a zip archive, it can be copied to different directory in the same archive, to another zip archive, or to a directory on the file system.

## Specifying Parameters

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names.

## Operation Failure

The operation fails if FilePath:

  * Is not a file 

  * Does not exist

  * Has invalid syntax

The operation also fails if the directory part of DirPath or NewFilePath:

  * Does not already exist

  * Does not permit user-writing due to insufficient authorization level

  * Has invalid syntax

The operation also fails if the file NewFilePath:

  * Already exists 

  * Has invalid syntax

## Copying From and To Zip Files and Across Platforms

If the the specified file FilePath is located in a ZIP archive, it can be copied to different directory in the same archive, to another ZIP archive, or to a directory on the file system.

When copying files to or from zip archives, or across operating systems or media, Uniface handles text files differently than binary files. It copies binary files as-is, but it automatically adjusts text file attributes so that EOL characters and optional character set conversions match the platform. This may result in changes in the file size, making it appear that source and target files are not the same. 

You can define the files to be treated as text files, or switch off automatic cross-platform text file handling using the $TEXT_FILE_EXTENSIONS assignment setting.

## iSeries

On the iSeries, the particular copy command that is used depends on the following circumstances:

  * When both the source and the destination use the IFS prefix, or when both do _not_ use the IFS prefix, the CPY command is used

  * When the source has the IFS prefix, but the destination does not, then CPYFRMSTMF is used

  * When the destination has the IFS prefix, but the source does not, then CPYTOSTMF is used.

## Example: Copying a File to Another Directory

The following example copies the file test.txt from the directory sub1dir in the current directory to the directory sub2dir in sub1dir:

     filecopy "sub1dir\test.txt", "sub1dir\sub2dir\"

or

     filecopy "sub1dir/test.txt", "sub1dir/sub2dir/"

or

     filecopy "[.sub1dir]test.txt", "[.sub1dir.sub2dir]"

ON VMS, version 5 is retained in the copied file; on other platforms, it is not: 

     filecopy "[.sub1dir]test.txt;5", "[.sub1dir.sub2dir]"

## Example: Copying a File to the Same Directory Under Another Name

The following example copies the file test1.txt to test2.txt in the same directory:

     filecopy "sub1dir\test1.txt", "sub1dir\test2.txt"

or

     filecopy "[.sub1dir]test1.txt", "[.sub1dir]test2.txt"

## Example: Copying a File to Another Directory Under Another Name

The following example copies the file test1.txt in the current directory to the file test2.txt in sub3dir in the current directory:

     filecopy "test1.txt", ".\sub3dir/test2.txt"

Table 2. History Version |  Change  
---|---  
9.1.01 |  Introduced  

**Related Information**  

Proc for File System Management

[$TEXT_FILE_EXTENSIONS](TEXT_FILE_EXTENSIONS.md "Specify the file extensions that are treated as text files, rather than binary files.")