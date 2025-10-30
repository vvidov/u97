[📋 Table of Contents](../toc.md)

---

# /lse

Copy language setups to a file. 

/lse {/lan=Language} {/var=Library} FileName

## Switches

  * /lan=

  * /var=

## Description

Copy the source for the language setup identified by Language and Library to File. The export format is XML. 

If the /lan subswitch is omitted, all the languages in library are copied. 

If the /var subswitch is omitted, the versions of language from all libraries are copied to file. 

If both the /lan and the /var subswitches are omitted, all language setups are copied. 

Remember that when you copy these definitions from File into a Repository, you must compile the language setups before they can be used. Use the command line switch /mes or choose  File  ► Compile  from one of the Define Language Setup forms. 

## Example: Using /lse

The following example copies all language setups from the library MYLIB to the file lang.xml: 

     /lse/var=mylib lang.xml

**Related Information**  

/mes