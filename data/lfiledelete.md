[📋 Table of Contents](../toc.md)

---

# lfiledelete

Delete the specified file, ignoring file redirections in the assignment file. 

lfiledelete FilePath

## Parameters

FilePathfile name, optionally preceded by the path to the file. The file can be located in a ZIP archive. Must _not_ end with a directory separator. 

## Return Values

Table 1. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Description

The lfiledelete statement deletes the specified file, ignoring any file redirections in the assignment file. 

## Specifying Parameters

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names..

## Operation Failure

The operation fails if FilePath:

  * Is not a file 

  * Does not exist

  * Is in use (locked)

  * Does not permit user-deletion due to insufficient authorization level

  * Has invalid syntax

The following example deletes the file test.txt in the directory sub1dir in the current directory:

     lfiledelete "sub1dir\test.txt"

VMS

     lfiledelete "[.sub1dir]test.txt;5"

Table 2. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support   

**Related Information**  

Proc for File System Management