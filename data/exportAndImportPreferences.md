[📋 Table of Contents](../toc.md)

---

# Export and Import Preferences 

To export preferences or user data, use the /cpy command line switch. 

Development Environment preferences are stored in the Repository in the entities USYSPRF.SYSENV and UUSPRPRF.SYSENV. Preferences are compiled into the entity OBJ.TEXT when you define or change them in the Development Environment. 

To export objects using the Uniface Development Environment:

  1. To export your preferences, use the [/cpy](cpy.md "Copy data from one DBMS to another.") command line switch to export the USYSPRF.SYSENV, UUSPRPRF.SYSENV, and OBJ.TEXT entities.
         
         /cpy sys:usysprf.sysenv xml:
         /cpy sys:uusrprf.sysenv xml:
         /cpy /whr="UCSUB=F" uuu:uobj.text xml:

  2. To import your preferences, use the /cpy switch again: 
         
         /cpy xml:USYSPRF.xml sys:usysprf.sysenv
         /cpy xml:UUSRPRF.xml sys:uusrprf.sysenv
         /cpy xml:UOBJ.xml uuu:uobj.text

**Related Information**  

Uniface Preferences