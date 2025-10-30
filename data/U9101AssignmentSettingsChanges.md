[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Changes in Assignment Settings

A number of changes have been made to assignment files and sections.

Table 1. New Assignment Settings and SectionsAssignment Setting or File Section | Description  
---|---  
[[META_CHARSET]](META_LANGUAGE_7487C3EC8053A6E842D6083E0E0D1509.html "The \[META_CHARSET\] section contains character mappings between Unicode and the character set specified in CharSet, for example \[META_Japanese\] or \[META_Western\].") | New file section containing character mappings between Unicode and the character set specified in LANGUAGE.  
[$ALLOW_NOBREAK_SPACE](ALLOW_NOBREAKSPACE.md "Allow non-breaking spaces \(0xA0\) in Proc code.") | Allow non-breaking spaces (0xA0) in Proc code.  
[$EXTENDED_SYNTAX](EXTENDED_SYNTAX.md "Specify which characters are allowed as extended characters \(~& or ~@\) in the field syntax definition.") | Specify which characters are allowed as extended characters (~& or ~@) in the field syntax definition.  
[$FILELOAD_SINGLE_LINE](FILELOAD_SINGLE_LINE.md "Strip end-of-line character from empty input file when fileload or lfileload is used.") | Strip end-of-line character from empty input file when using fileload and lfileload.  
[$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).") | Specify the allowed character set for the FUL shorthand code for field syntax.  
[$GAIJI](GAIJI.md "Allow the use of Japanese Gaiji characters.") | Allows the use of Japanese Gaiji characters.  
[$META_IN_TRX](META_IN_TRX.md "Set the data storage format of String fields with the U* packing code to XML or TRX.") | Sets the data storage format of String fields with the U* packing code to XML or TRX.   
[$SEARCH_SKELETON](SEARCH_SKELETON.md "Specify the order of searching for layout definitions of server pages.") | Specify the order of searching for layout definitions of server pages.  
[$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md "Specify the character set used for String fields with the W packing code.") | Specifies the character set used for String fields with the W packing code.  
[$ZIP_CHARSET](ZIP_CHARSET.md "Sets the character set used for reading and writing from zip archives.") | Sets the character set used for reading and writing to zip archives. If not specified, $SYS_CHARSET is used  
[$ZIP_NEW_LINE](ZIP_LINECRLF.md "Sets the character to be used as the end-of-line when writing to zip files.") | Specify the end-of-line charater to use when reading and writing to zip files. If not specified, $NEWLINE is used.  
  
Table 2. Deprecated, Replaced, or Removed Assignments SettingsUniface 8 | Uniface 9 replacement  
---|---  
$DOUBLE_WIDTH=8 | $GAIJI=true  
$DOUBLE_WIDTH=33 | $GAIJI=false  
$ONE_BYTE_STORAGE | None  
$TESTMODE_DESCRIPTORS | $CHECK_SIGNATURE_ID.   
  
## Zip Path Assignments

Assignment file redirections now accept zip archive definitions. For example:

    [FILES]
    ; All forms compiled into a ZIP archive
    *.frm        =   myforms.zip:*.frm
    ; All xml files are imported from the sources ZIP in the installation directory
    umeta.xml    =   usys:..\sources\sources.zip:umeta.xml
    usource.xml  =   usys:..\sources\sources.zip:usource.xml
    udefault.xml =   usys:..\sources\sources.zip:udefault.xml

**Related Information**  

Uniface 9.5: Changes in Assignment Settings

Uniface 9.4: Changes in Assignment Settings

Uniface 9.3: Changes in Assignment Settings

Uniface 9.2: Changes in Assignment Settings