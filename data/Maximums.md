[📋 Table of Contents](../toc.md)

---

# Maximums

The maximum values that occur throughout Uniface are inherent limits that you need to consider as you develop applications. Your DBMS or operating system may impose further restrictions of its own. 

Uniface uses UTF-8 as its internal characters set and this is used when calculating limits in bytes. Characters in other character sets (as defined by $DEF_CHARSET and $SYS_CHARSET) are converted to UTF-8, which can mean that a value may fit in your system character set, but is too large for UTF-8.

Table 1. Various Maximum Values What  |  Maximum   
---|---  
Limits for Uniface:  |    
Number of parameters on command line |  64  
Number of characters per parameter on command line |  256  
Number of characters on command line |  16384 Your operating system limit applies  
Size of a search profile  |  8192 bytes (UTF8)  
Number of operators for read u_where and Query-by-Form combined  |  Limited by available memory, and the limits imposed by the database connectors  
Size of a signature parameter for C and COM call-in and call-out |  10 MB  
Size of a string parameter for web service call-out |  400 MB on 32-bit systems  
1 GB on 64-bit systems.  
Size of a Uniface component signature parameter  |  2 GB (UTF8)  
Limits for global objects: |    
Length of object names  |   
Value of a counter  |  2,147,483,647   
Limits for entities:  |    
Number of fields in one entity  |  Your DBMS limit applies  
Size of a fixed-length part of record  |  For more information, see [DBMS Connector Limits](ConnectorLimits.md "Each database can impose restrictions on the size, number or length of tables, records, fields, keys, and indexes.").   
Size of an index or primary key  |  For more information, see [DBMS Connector Limits](ConnectorLimits.md "Each database can impose restrictions on the size, number or length of tables, records, fields, keys, and indexes.").   
Number of relationships for a foreign key (in a supertype)  |  64   
Limits for fields:  |    
Number of places defined right of decimal in a packing code  |  9   
Length of a display format  |  31 characters   
Lines of text entered in a unifield  |  32,766   
Length of data in an edit box  |  64 KB (UTF8)  
Limits for components:  |    
Size of a component, width  |  340 character cells   
Size of a component, height  |  1000 lines   
Size of a component window, width  |  340 character cells   
Size of a component window, height  |  600 lines   
Number of fields painted  |  About 4000   
Size of label |  255 bytes (UTF8)  
Size of a ValRep in a list box, drop-down list, or combo-box |  32768 items1  
Size of a radio group  (The maximum size of the ValRep for a radio group is 512 bytes. This is about 25 buttons of average size.)  |  About 25  
Length of a logical widget name  |  16 characters   
|   
Limits of the Proc language:  |    
Length of a message string set by askmess or message |  512 bytes (UTF8)  
Length of an askmess reply string  |  512 bytes (UTF8)  
Number of replies for askmess |  25   
Length of a component constant or global constant name  |  32 characters   
Length of a component constant or global constant description  |  25 characters   
Length of a single Proc statement  |  1000 bytes (UTF8)  
Length of the contents of a trigger  |  10 MB (UTF8)  
Length of a Proc label |  128 characters  

____________________

1|  If you require a ValRep that is larger than this, you should set the $NO_VALREP_CHECK assignment setting  
---|---