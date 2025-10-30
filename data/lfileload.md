[📋 Table of Contents](../toc.md)

---

# lfileload

Copy the contents of the specified file into the target object, ignoring any file indirections in the assignment file. 

lfileload{/text |/image | /raw | /web {/raw}} FilePath, Target {, UnicodeFormat | CharSet}

## Switches

  * /texttranslates the raw data from FileName to the system character set or the UnicodeFormat. This is the default behavior.

  * /imagereads the raw data from FilePath, assuming that this data is an image. An initial hash character (#) is added to the data before copying the data to Target. (The hash character is an indicator to show that image data follows.) No further conversion is performed on the data. 

  * /rawbehaves similarly to the /image switch, except that the data in FilePath is assumed not to be an image; an initial hash character (#) is not added. No further conversion is performed on the data. 

  * /webwhen used in forms running in the Web Application Server, it loads files that were uploaded via the browser. The files are in raw format, therefore there is no need to combine the /web and /raw switches, although this is allowed syntactically. 

## Parameters

  * FilePathfile name, optionally preceded by the path to the file. The file can be located in a zip archive, but must _not_ end with a directory separator. 

  * Targetname of a field, a variable, or a parameter to receive the data. 

  * UnicodeFormatUnicode encoding format of the input file. It can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. Valid values are: UTF-8, UTF-16, UTF-16BE, UTF-16LE, UTF-32BE and UTF-32LE. If not specified, the system character set is used.

  * CharSetcharacter set; overrides the value of the system character set ($SYS_CHARSET). For a list of suppported character sets, see $SYS_CHARSET.

## Return Values

Table 1. Values returned by lfileload in $status  Value  |  Meaning   
---|---  
>=0  |  The number of bytes in Target.   
-1  |  An I/O error occurred while reading FileName.   
-4  |  Cannot open FileName.   
  
Table 2. Values commonly returned by $procerror following fileload and lfileload Value  |  Error constant  |  Meaning   
---|---|---  
-4  |  <UIOSERR_OPEN_FAILURE> |  The table or file could not be opened. The entity is not painted or the corresponding table or file does not exist in the database.   
-12  |  <UIOSERR_FILE_READ_WRITE> |  An error occurred while trying to read or write to the file.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1113  |  <UPROCERR_PARAMETER> |  Parameter name not valid or not defined.   
-1114  |  <UPROCERR_LOCAL_VARIABLE> |  Local variable name not valid or not defined.   
-1115  |  <UPROCERR_COMPONENT_VARIABLE> |  Component variable name not valid or not found.   
-1116  |  <UPROCERR_GENERAL_VARIABLE> |  General variable not valid.   
-1117  |  <UPROCERR_GLOBAL_VARIABLE> |  Global variable name not valid or not found.   
  
## Use

Allowed in all Uniface component types.

## Description

The lfileload statement copies the contents of FilePath to the specified Target, ignoring any file indirections in the assignment file. 

Used without the /image or /raw switch, lfileload converts the data to be stored from the character set specified by the assignment setting $SYS_CHARSET or with the UnicodeFormat, if specified. 

lfileload checks for a Unicode Byte-Order-Mark (BOM), a special character to recognize the encoding. If no BOM is available, the indicated character set is used:

Table 3. Character Set Used if Unicode BOM Not AvailableCharacter Set Specified by UnicodeFormat | Character Set Used  
---|---  
UnicodeFormat is not specified | Character set specified by the $SYS_CHARSET assignment setting  
UTF-8 | UTF-8  
UTF-16 or UTF-32 | Big-Endian character set; either UTF-16BE or UTF-32BE, according to Unicode specification   
  
If the UnicodeFormat is specified as UTF-16BE, UTF-16LE, UTF-32BE or UTF-32LE, lfileload does not check the Unicode BOM because the character set is explicitly provided.

To strip the end-of-line character from an otherwise empty input file, so the resulting data is truly empty, use the assignment setting $FILELOAD_SINGLE_LINE.

If you want to copy contents from a file located on a network, use fileload.

## Specifying the File Name

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Syntax of File and Directory Names..

## Operation Failure

The operation fails if FilePath:

  * Does not exist

  * Does not permit user-reading due to insufficient authorization level

  * Has invalid syntax

Table 4. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support  Added optional parameter UnicodeFormat  

**Related Information**  

[fileload](fileload.md "Copy the contents of the specified file into the specified field or variable.")

[lfiledump](lfiledump.md "Copy the contents of the source object to the specified file on the local file system, ignoring file redirections that might occur in the assignment file.")

$SYS_CHARSET

[$FILELOAD_SINGLE_LINE](FILELOAD_SINGLE_LINE.md "Strip end-of-line character from empty input file when fileload or lfileload is used.")