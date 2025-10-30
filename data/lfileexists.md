[📋 Table of Contents](../toc.md)

---

# $lfileexists

Returns a value that indicates whether the specified file or directory exists.

$lfileexists (FilePath | DirPath)

## Parameters

  * FilePathfile name, optionally preceded by the path to the file. Must _not_ end with a directory separator.

  * DirPathdirectory name, optionally preceded by the path to the directory. Must end with a directory separator 

## Return Values

Table 1. Values returned on all systems except AS/400 Value  |  Meaning   
---|---  
0  | File or directory does not exist  
1 | File exists  
2  | Directory exists  
4 | File exists in a ZIP archive   
5 | Directory exists in a ZIP archive  
  
Table 2. Values returned on AS/400 Value  |  Meaning   
---|---  
0  | File or directory does not exist  
1 | File member, or another object in a library, exists  
2  | File containing zero or more members  
3 | Library exists  
  
Table 3. Values comonly returned in $status and $procerror Value  |  Error constant  |  Meaning  
---|---|---  
0 |  |  Successful  
-13 |  <UIOSERR_OS_COMMAND> |  An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
  
## Use

Allowed in all Uniface component types.

## Specifying File and Directory Paths

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names.

## VMS

On VMS, $lfileexists first checks for file, then for directory.

## Example: Checking if a File Exists

The following example checks whether the file test.txt exists in the directory sub1dir and, if so, loads it:

     $file$ = "sub1dir\test.txt"
    ; or $file$ = "sub1dir/test.txt"
    ; or $file$ = "[.sub1dir]test.txt"
    ; or $file$ = "[.sub1dir]test.txt;5" ; (VMS specific)
    if ($lfileexists($file$) = 1) lfileload $file$, $content$

Table 4. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support   

**Related Information**  

Proc for File System Management