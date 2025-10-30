[📋 Table of Contents](../toc.md)

---

# lfiledump

Copy the contents of the source object to the specified file on the local file system, ignoring file redirections that might occur in the assignment file. 

lfiledump {/text {/nobom} { /append} | /image | /raw | /web } Source, FileName {, UnicodeFormat | CharacterSet}

## Switches

  * /texttranslates the raw data from Source to the system character set or to the UnicodeFormat, if specified. This is the default behavior.

  * /appendappends the contents of Source to the specified FileName. If FileName does not exist, it is created. The /append switch cannot be used in conjunction with /image and /raw. 

  * /nobomomits the Unicode Byte-Order-Mark (BOM) when writing Unicode (if UnicodeFormat is specified or $SYS_CHARSET is set to UTF8). 

  * /imagewrites the raw data from Source, assuming that this data is an image. An initial hash character (#) is removed from the data before writing. (The hash character is an indicator to show that image data follows.) No further conversion is performed on the data in Source. 

  * /rawwrites the raw data from Source; an initial hash character (#) is not removed. No further conversion is performed on the data in Source, which is encoded as UTF-8. 

  * /webin forms running in the Web Application Server, copies files that were downloaded via the browser. The files are in raw format .

## Parameters

  * Sourcesource object containing the contents to be copied. It can be a literal field name, or a string, a variable, or function.

  * FileNamedestination path and file name of the output file, which can include a ZIP archive. The total length of the path and file name cannot exceed 255 bytes, and the name must _not_ end with a directory separator.

  * UnicodeFormatUnicode encoding format of the input file. It can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. Valid values are: UTF-8, UTF-16, UTF-16BE, UTF-16LE, UTF-32, UTF-32BE and UTF-32LE. If not specified, the system character set is used.

  * CharacterSetcharacter set; overrides the character set specified by $SYS_CHARSET. 

If the data is save to an XML file, the character set is mapped to an IANA-approved name that matches the character set. For example, if CP1252 or LATIN1 is specified, ISO-8859-1 is used for character set encoding. See [XML Encoding to Character Set Mappings](filedump_18E5FCBB690E3F46C75C9000EE7AD8B2.html#reference_18E5FCBB690E3F46C75C9000EE7AD8B2__section_906A110CB723438B80B5C5CE2CB5E989). 

## Return Values

Table 1. Values returned by filedump and lfiledump in $status Value  |  Meaning   
---|---  
>=0  |  The number of bytes from Source written to FileName.   
-1  |  An I/O error occurred while writing FileName.   
-4  |  Cannot open FileName.   
-13 | An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
-16  |  Network error: unknown.   
-17  |  Network error: pipe broken.   
-18  |  Network error: failed to start new server.   
-19  |  Network error: fatal.   
  
Table 2. Values commonly returned by $procerror following filedump and lfiledump Value  |  Error constant  |  Meaning   
---|---|---  
-4  |  <UIOSERR_OPEN_FAILURE> |  The table or file could not be opened. The entity is not painted or the corresponding table or file does not exist in the database.   
-12  |  <UIOSERR_FILE_READ_WRITE> |  An error occurred while trying to read or write to the file.   
-13 | <UIOSERR_OS_COMMAND> | An error occurred while trying to perform the OS command. Set /pri=64 to display the exact error in the message frame.  
 |  <UNETERR_*> (-16 through -30)  |  Errors during network I/O.   
  
## Use

Allowed in all Uniface component types.

## Description

The lfiledump statement copies Source directly to the local file system, ignoring file redirections that might occur in the assignment file. This is in contrast to filedump, which observes file redirections in the assignment file.

The file FileName is created if it does not already exist. If FileName is an existing file, its contents will be overwritten, unless you specify the /append option. 

The statement fails if FileName is in use (locked), has an invalid syntax, or the user does not have authorization to write files.

If the output file or location does not contain enough space to write the entire contents of the Source, the data is truncated and -12 <UIOSERR_FILE_READ_WRITE> is returned in $procerror. 

## Specifying the File Name

  * Each specification can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * The total length of any path (or file name or directory name) must not exceed 255 bytes. 

  * Valid generic directory separators are the backward slash (\), the forward slash (/) , and the period (.) in combination with square brackets ([a.b]). These are translated to the platform-specific separators. 

  * No wildcards are allowed in any path, except for $ldirlist and $dirlist, which allows the Uniface wildcards ? (GOLD ?) and * (GOLD *) in the directory name, for example ab?, or in its suffix, for example abc\*.txt.

  * The semicolon (;) is interpreted as a file version separator _only_ on VMS; it is removed for other platforms. If Uniface encounters any other character in a path name, it stops interpretation and passes the string as is.

For more information, see Proc for File System Management.

## Writing Unicode

Used without the /image or /raw switch, the data is converted and stored to the UTF8 character set, or with the UnicodeFormat (if specified). 

If a Unicode format is specified, either by the UnicodeFormat parameter or the $SYS_CHARSET assignment, a Unicode Byte-Order-Mark (BOM) is written. This is a special character to recognize the encoding. 

However, the BOM can cause problems with some standards and applications. For example, the Unicode type for JSON data must be deduced from the first characters of the JSON text itself, rather than the BOM. In such cases, you can prevent the BOM from being written by using the /nobom qualifier.

![Note icon](../images/note_icon.gif)Note: You can change the application behavior so that the BOM is never written, even if /nobom is omitted. To do so, use the $NO_BOM_UTF8 assignment setting.

## Writing XML

If the first line of data contains an XML declaration, the encoding attribute is added (if not already present) to specify the character set to use in the XML string. The value of the XML encoding attribute is derived from the UnicodeFormat or CharacterSet specified in the statement, or otherwise from the $SYS_CHARSET. 

For example:

  * If $SYS_CHARSET=CP1252 and no CharacterSet is specified, <?xml version="1.0"> is copied as:
        
        <?xml version="1.0" encoding="ISO-8859-1"?>

  * If $SYS_CHARSET=SJIS and no CharacterSet is specified, <?xml version="1.0"> is copied as:
        
        <?xml version="1.0" encoding="Shift_JIS"?>

  * If $SYS_CHARSET=CP1252 and CharacterSet is specified as "CP1252", <?xml version="1.0"> is copied as:
        
        <?xml version="1.0" encoding="ISO-8859-1"?>

Even though CharacterSet has been explicitly set, CP1252 is not an accepted name for an XML encoding, so it has been converted to an equivalent ISO encoding. 

There are some differences between the character sets and the encoding formats, especially between Windows code page 1252 and ISO-8859-1. For this reason, It is best practice to specify the encoding yourself, either by including the encoding attribute in the data, or by specifying the CharacterSet attribute. 

To ensure that a Windows code page encoding is used, you must use the format windows-nnnn, wherennnn is the code page number. 

Table 3. History Version |  Change  
---|---  
9.1.01 |  Added ZIP file support  Added optional parameter UnicodeFormat  
9.6.04 |  Added /nobom switch  

**Related Information**  

[filedump](filedump.md "Copy the contents of the source object to the specified file.")

$SYS_CHARSET

[$NO_BOM_UTF8](NO_BOM_UTF8.md "Determines whether Uniface writes a Unicode Byte-Order-Mark \(BOM\) when the UTF-8 format is specified in $SYS_CHARSET or with filedump or lfiledump.")

Proc for File System Management