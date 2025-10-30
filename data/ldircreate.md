[📋 Table of Contents](../toc.md)

---

# ldircreate

Create the specified directory in the working directory, ignoring redirections in the assignment file. 

ldircreate NewDirPath

## Parameters

NewDirPathdirectory name, optionally preceded by the path to the directory, which can be in a zip archive. Must end with a directory separator. 

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The ldircreate statement creates the specified directory in the current working directory, ignoring any file redirections in the assignment file. 

## Specifying the Directory

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names.

## Operation Failure

The operation fails if NewDirPath:

  * Already exists

  * Does not permit user-creation due to insufficient authorization level

  * Has invalid syntax

## Unix

On Unix, the directory is created with read and write access on world, group, and user level.

## iSeries

On iSeries, ldircreate creates a library or a file in a library or, when the IFS prefix is used, a directory in the IFS.

If used without the IFS prefix, a library, or a file in a library, is created. Libraries cannot have sublibraries, so no more than one directory separator is allowed. That is, the only allowed syntax is library/ or file or library/file. 

If used with the IFS prefix, an IFS directory is created. Directories in the IFS can have subdirectories, but the different file systems existing in the IFS have their own rules and limitations. For more information, see [File-Naming Considerations on iSeries](FileNamingConsiderations_AS400.md "On the iSeries \(AS/400\), there are two main types of file systemsthe default library system and the Integrated File System \(IFS\).").

## Example: Creating a Directory in the Current Working Directory

The following Proc code creates a directory with the name coffee in the current working directory:

     ldircreate "coffee"

## Example: Creating a Directory in an Existing Directory

The following Proc code creates a directory with the name coffee in the directory sub1dir in the current directory:

     ldircreate "sub1dir\coffee\"

or

     ldircreate "[.sub1dir.coffee.]"

Table 2. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support   

**Related Information**  

Proc for File System Management