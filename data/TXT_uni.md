[📋 Table of Contents](../toc.md)

---

# uni

Connector option that defines the default Unicode encoding used by the TXT connector. The encoding for a specific entity can be specified using the /uni switch in an entity-to-connector assignment.

Default Unicode encoding:

[DRIVER_SETTINGS]  
USYS$TXT_PARAMS uni= utf8 | utf16 | utf16le | utf16be | utf32 | utf32le | utf32be

Entity-specific Unicode encoding:

[ENTITIES]  
Entity   $TXT: FileName/append/uni= utf8 | utf16 | utf16le | utf16be | utf32 | utf32le | utf32be

## Values

Unicode comes in various encodings, such as UTF8, UTF16, and UTF32, which determine the number of bytes used to represent a character. The le and be suffixes refer to little endian and big endian byte order.

For UTF16 and UTF32, these encodings are in the native endian-ness of the machine. This means that a file written in UTF32 on a little-endian machine is actually written in UTF32LE. On a big-endian machine, it will not be seen as UTF32 because that is interpreted as UTF32BE and will require a conversion. For more information, see [Data Conversion](TXT_MISCELLANEOUS_0EB21BFCCBDE0C2BB31E7742B60882B5.html#concept_0EB21BFCCBDE0C2BB31E7742B60882B5__section_13CA31B07B704ED0A4225E7118915661).

## Description

Use the uni connector option to specify the default Unicode encoding used by the TXT connector. If this setting is not present, the default encoding specified by $DEF_CHARSET is used.

The encoding for a specific entity can be specified using the /uni switch in an entity-to-connector assignment. If the /uni switch is used, it overrides the encoding defaults specified in USYS$TXT_PARAMS. 

## Byte Order Mark (BOM)

The encoding of a Unicode file is defined by the byte order mark (BOM) and all of the data must be in that encoding. This has the following implications for reading and writing text files using the TXT connector: 

  * If an entity specifies a file that already exists, the BOM in that file will be read and will override any encoding specification in the assignment file.

  * If no BOM is present and the assignment file specifies Unicode encoding, an error will be returned. 

  * If the file does not exist and a Unicode encoding is specified, a BOM will be written. 

  * If a second entity appends data to the same files but has a different Unicode encoding specified, it will be ignored and the encoding of the creator of the file will be used. 

  * If the entity contains diverse fields that cannot all be converted to the desired Unicode encoding, then no BOM will be written. 

![Note icon](../images/note_icon.gif)Note: By setting the bom connector option (or /bom switch for an entity), you can define whether or not the TXT driver writes or requires a BOM to be present in Unicode files. For more information, see [bom](TXT_bom.md "Connector option that determines whether a Byte Order Mark \(BOM\) is required in Unicode files accessed by the TXT connector. The behavior for a specific entity can be specified using the /bom switch in an entity-to-connector assignment.").

## Example: Configuration for Unicode

The following example shows how you can configure the TXT connector for Unicode.

     [SETTINGS]
    $DEF_CHARSET=utf8 ![Reference to callout number 1](../images/zzCallout1.png)
    
    [DRIVER_SETTINGS]
    TXT = U2.0 
    USYS$TXT_PARAMS = uni=utf16 ![Reference to callout number 2](../images/zzCallout2.png)
    
    [PATHS]
    $TXT = TXT 
    
    [ENTITIES]
    Entity1.cs   $TXT:Entity1.fdd/append/uni=utf16 ![Reference to callout number 3](../images/zzCallout3.png)
    Entity2.cs   $TXT:Entity2.fdd/append/uni=utf32be

![Callout number 1](../images/zzCallout1.png)|  Set the default character for storing data in String fields with C packing code to Unicode UTF8.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  Set the default encoding for the TXT connector to UTF8.  
![Callout number 3](../images/zzCallout3.png)|  Override the default encoding for specific entities that the TXT connector handles