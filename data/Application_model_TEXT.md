[📋 Table of Contents](../toc.md)

---

# TEXT

The entities of the application model TEXT contain information which is accessed at run time by all Uniface applications. These entities are located on the path $UUU. 

The Uniface Development Environment is responsible for maintaining the information stored in the entities of the application model TEXT. 

Table 1. Entities of the TEXT application model Entity  |  Can create overflow table or file?  |  Description   
---|---|---  
UOBJ  |  Y  |  Compiled versions of all global objects, plus counters, permissions, and preferences.   
USYSANA  |  Y  |  Global information from ULANA: descriptors for entities (analyzed application models) and for compiled signatures.   
  
## UOBJ.TEXT

UOBJ contains compiled versions of global objects. Compiled global variables are stored in a single occurrence per library; other global objects are identified by name, library, and, where applicable, language. (Compiled startup shells and components are stored as system-level files.) In addition, UOBJ contains counters, permissions, and preferences. 

To improve performance, you can move UOBJ information into a Dynamic Object Library (DOL) or a UAR file. 

![Note icon](../images/note_icon.gif)Note: It is possible for compiled global objects to be stored in files rather than in UOBJ.TEXT. For more information, see Resources Output Path ($RSO).

## USYSANA.TEXT

USYSANA contains global analyzed application model information (descriptors for entities) and global information for compiled signatures. Occurrences are added to USYSANA from ULANA by the Update USYSANA utility. 

![Note icon](../images/note_icon.gif)Note: It is possible for compiled descriptors and signatures to be stored in files rather than in ULANA.DICT or USYSANA.TEXT. For more information, see Resources Output Path ($RSO).