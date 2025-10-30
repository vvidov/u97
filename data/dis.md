[📋 Table of Contents](../toc.md)

---

# /dis

Create a set of application distribution files containing compiled application objects. 

/dis dol | numgen | lib=LibName, {LibName, ...} 

## Parameters

  * dolcreates distribution files containing global objects, language-specific objects, and icons

  * numgencreates numgen.xml containing counters from all libraries

  * libcreates usysLibName.dis file, containing objects from LibName that are present in UOBJ.TEXT.

## Use with

idf.exeUniface Development Environment

## Description

![Note icon](../images/note_icon.gif)Note: It is preferable to use UAR files for distributing applications. The /dis switch is supported for compatiblity reasons.

The /dis command creates a set of distribution files containing compiled objects. DIS files use the zip compression format and can be examined using the Uniface Resource Manager or other zip tool.

By default, the distribution files are created in the installation directory USYS. The parameters determine the objects distributed. The contents of the distribution files are summarized in the following table: 

Table 1. Uniface Distribution Files File  |  Compiled Objects   
---|---  
usys.dis |  Global Procs and variables, keyboard translation tables, device translation tables, and panels from the library USYS.  Messages, help texts, language setups, menus, and menu bars from the library USYS for the language USA.   
usysicon.dis |  All glyphs from library USYS for language USA.   
usysLanguage.dis |  All objects from library USYS for language Language.   
usysappl.dis |  All objects not included in other files, that is, objects _not_ in libraries USYS and REL and _not_ for language USA.   
usysLibName.dis | Objects from LibName that are present in UOBJ.TEXT  
numgen.xml |  Counters from all libraries.   
  
The distribution files built with /dis contain only compiled objects, not their sources. Depending on the configuration, the compiled objects may be located in resource files, UOBJ.TEXT, or usys.dol. If the $RESOURCES_OUTPUT setting is present in the assignment file, the compiled objects are located resource files in subdirectories of the working directory. Otherwise, they are in UOBJ.TEXT and/or uobj.dol. 

The distribution files can be used to create the dynamic object library usys.dol using the /ins switch. 

Distribution files (*.dis) and dynamic object libraries (*.dol) are non-DBMS files. The assignments that are in effect when they are created or referenced determine the actual location of these files. 

**Related Information**  

/ins