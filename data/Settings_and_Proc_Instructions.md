[📋 Table of Contents](../toc.md)

---

# Unicode-Related Settings and Proc Instructions

Assignment settings and Proc instructions influence the use of Unicode in your applications.

Table 1. Unicode-Related Assignment Settings Setting |  Description  
---|---  
$GAIJ |  If the Unicode private area ranged from E000 to F8FF is needed for your application, set $GAIJ to 0. For more information, see [$GAIJI](GAIJI.md "Allow the use of Japanese Gaiji characters.").  
$META_IN_TRX |  To let U*-String fields hold Unicode characters, set $META_IN_TRX=0. For more information, see [$META_IN_TRX](META_IN_TRX.md "Set the data storage format of String fields with the U* packing code to XML or TRX.").  
$WIDE_CHAR_BEHAVIOR |  If the database only supports Unicode BMP, set $WIDE_CHAR_BEHAVIOR=BMP. For more information, see [$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md "Specify the character set used for String fields with the W packing code.").  
[META_CHARSET] |  Make your own mappings between Unicode and the meta character set. For more information, see [[META_CHARSET]](META_LANGUAGE_7487C3EC8053A6E842D6083E0E0D1509.html "The \[META_CHARSET\] section contains character mappings between Unicode and the character set specified in CharSet, for example \[META_Japanese\] or \[META_Western\].").  
  
Table 2. Unicode-Related Proc Functions and Statements Proc instruction |  Description  
---|---  
$string |  Generate Unicode characters from their codes.   
fileload, lfileload |  Specify the Unicode format in the CharacterSetName parameter to load a Unicode file into Uniface.  
filedump, lfiledump |  Specify the Unicode format in the CharacterSetName parameter to write texts into a Unicode file.  

**Related Information**  

[$string](string.md "Return a string containing the replacement of each named XML entity in the input parameter string by the character represented by the entity. \(XML entities are character mappings; they are not the same as Uniface entities.\)")

[Proc for File System Management](procForLocalFileSystems.md "Uniface provides Proc statements and functions for managing local files and directories")