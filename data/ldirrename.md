[📋 Table of Contents](../toc.md)

---

# ldirrename

Rename the specified directory, ignoring redirections in the assignment file. 

ldirrename DirPath, NewDirName

## Parameters

  * DirPathdirectory name, optionally preceded by the path to the directory.

  * NewDirPathnew directory name, optionally preceded by the path to the directory. Must _not_ end with a directory separator.

The directory can be located in a ZIP archive. 

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The ldirrename statement renames the specified directory DirPath to NewDirName, ignoring any file redirections in the assignment file. 

## Specifying the Directory

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names.

## Operation failure

The ldirrename operation fails if DirPath:

  * Is not a directory

  * Does not exist

  * Is not empty

  * Is in use (locked)

  * Is the current directory or root

  * Does not permit user-renaming due to insufficient authorization level

  * Has invalid syntax

The operation also fails if NewDirName:

  * Already exists 

  * (for example, if it ends with a directory separator)

## iSeries

When used without the IFS prefix, renaming libraries is only possible for libraries that are not in use and not on somebody elses library list. The same applies for files in libraries. Negative return values can be expected.

When used with an IFS prefix, directories can be renamed in the same way as on Unix systems.

For more information, see [File-Naming Considerations on iSeries](FileNamingConsiderations_AS400.md "On the iSeries \(AS/400\), there are two main types of file systemsthe default library system and the Integrated File System \(IFS\).")..

## Example: Using ldirrename

The following Proc code renames the directory drinks\coffee to drinks\tea:

     ldirrename "drinks\coffee\", "tea"

or

     ldirrename "[drinks.coffee]", "tea"

Table 2. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support   

**Related Information**  

Proc for File System Management

[dirrename](dirrename.md "Rename the specified directory.")

[filerename](filerename.md "Rename the specified file within the same directory.")

lfilerename