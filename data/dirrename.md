[📋 Table of Contents](../toc.md)

---

# dirrename

Rename the specified directory. 

dirrename DirPath, NewDirName

## Parameters

  * DirPathdirectory name, optionally preceded by the path to the directory. 

  * NewDirPathnew directory name, optionally preceded by the path to the directory. Must _not_ end with a directory separator.

The directory can be located in a zip archive. For more information, see Syntax of File and Directory Names..

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The dirrename statement renames the specified directory DirPath to NewDirName, taking file redirections in the assignment file into account. 

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

## Operation Failure

The operation fails if DirPath:

  * Is not a directory

  * Does not exist

  * Is not empty

  * Is in use (locked)

  * Is the current directory or root

  * Does not permit user-renaming due to insufficient authorization level

  * Has invalid syntax

The operation also fails if NewDirName:

  * Already exists 

  * Has invalid syntax (for example, if it ends with a directory separator)

## iSeries

Renaming libraries is only possible for libraries that are not in use and not on somebody else's library list. Therefore, the Proc programmer must be prepared for a negative return value when renaming libraries. The same applies for files in libraries. IFS directories can be renamed in the same way as on Unix systems.

The following Proc code renames the directory drinks\coffee to drinks\tea:

     dirrename "drinks\coffee\", "tea"

or

     dirrename "[drinks.coffee]", "tea"

Table 2. History Version |  Change  
---|---  
9.1.01 |  Introduced  

**Related Information**  

Proc for File System Management

ldirrename

filerename

lfilerename