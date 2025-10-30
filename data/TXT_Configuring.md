[📋 Table of Contents](../toc.md)

---

# Configuring the TXT Connector

To configure the TXT connector and data access, edit the application assignment file.

The TXT connector is only available on Windows, Unix, and OpenVMS. 

  1. In the [DRIVER_SETTINGS] section, specify the connector and version. 
         
         [DRIVER_SETTINGS]
         TXT = U2.0

  2. Optionally, define the default Unicode encoding for _all_ entities handled by the TXT connector. Set the uni=UnicodeEncoding connector option with USYS$TXT_PARAMS. 

For example:
         
         [DRIVER_SETTINGS]
         TXT = U2.0
         USYS$TXT_PARAMS uni=utf8

If this is not present, the default character encoding is used, as defined by $DEF_CHARSET. 

For more information, see uni and [$DEF_CHARSET](DEF_CHARSET.md "Specify the default character set used for storing data in String fields with C packing code.").

  3. In the [PATHS] section of the assignment file, define a path for the connector:
         
         [PATHS]
         $TXT        TXT

You can then use this definition in path redirections. 

  4. In the [ENTITIES] section. specify the entity-to-path assignments for each entity that reads or writes text files, using the following format:

Entity.Model = $txt:{Directory\\}Entity.ffd{/append} {/uni=UnicodeEncoding}

     * /appendenables the TXT connector to read and append data in a text file. If omitted, the TXT connector implicitly creates the file or overwrites it. 

     * /unispecifies the Unicode encoding to use for a specific entity. If omitted, the encoding defaults to that specified by USYS$TXT_PARAMS. 

For example:
    
    [ENTITIES]
    Entity1.cs   $TXT:entity1.fdd/append/uni=utf16
    Entity2.cs   $TXT:entity2.fdd/append/uni=utf32

**Related Information**  

[Entity-to-Path Assignments](Entity_to_path_assignments.md "Entity-to-path assignments are used to provide and additional or alternative names or paths for entities.")