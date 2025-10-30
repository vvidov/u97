[📋 Table of Contents](../toc.md)

---

# Database Access on EDB

Specify the logon path for the EDB connector with the following assignment: 

    $EDB = EDB:FullyQualifiedVolumeName||EDBPassword 

## Access to Contacts and Calendar Data

The Contacts and Calendar applications store their data in the volume \pim.vol. 

User names are not used in EDB, but volumes can have a password. The volume \pim.vol does not have a password, so the $EDB path in the assignment file to access the data from Contacts and Calendar must reflect this. 

    $EDB = EDB:\pim.vol||

## Entity Names

EDB databases (that is, tables) within \pim.vol have names with embedded spaces, such as Contacts Database, Appointments Database, and Tasks Database. These names are not allowed for Uniface entities, so you must use the [ENTITIES] section in the assignment file to map alternative entity names to the correct name in EDB. For example, you can name the entity CONTACTS_DATABASE in Uniface, and use the following mapping in the assignment file: 

    [ENTITIES]
    CONTACTS_DATABASE    Contacts Database

## Field Names

Properties (that is, fields) do not necessarily have a name in EDB. If a property does not have a name, the system returns its property ID in decimal, prefixed with col as its name. The databases in volume \pim.vol all have nameless properties, so all property names start with col followed by a long number, for example col1234567. In Uniface, the name of the field in the CONTACTS_DATABASE is thus COL12345678. You must use the Description field to clarify the meaning of a particular field since its name will not give you any hints as to its purpose.