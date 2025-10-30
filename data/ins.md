[📋 Table of Contents](../toc.md)

---

# /ins

Install (or reinstall) the requested Uniface information from the installation kit.

/ins meta | {dol {iconLanguageCode LanguageCoden}{lib=LibName{,LibName,...} } } 

## Parameters

  * metainstall definitions for the meta dictionary (from umeta.xml). Ensure that the logon information in the assignment file is complete, otherwise an error is returned.

  * dolbuild (or rebuild) USYS:usys.dol from the required distribution files. If usys.dol does not exist, it is created; if usys.dol exists, it is replaced. If no objects are specified, only the standard installation objects are included in the usys.dol.

  * iconinclude Uniface glyphs in the usys.dol.

  * LanguageCodeinclude language-related objects for the specified languge in the usys.dol. 

  * lib=append usysLibname.dis to the DOL file. 

## Use with

idf.exe

## Description

The /ins command installs meta dictionary definitions or recreates the usys.dol file using specific objects. The specified objects (language related objects and icons) are combined with the standard installation objects in usys.dol. 

## Creating DOL Files

When you create or update usys.dol, you must ensure that the application using the /ins dol switch is the only process using usys.dol. 

The required objects for installation are added to usys.dol from the following distribution files: 

Table 1. Uniface Distribution Files File  |  Compiled Objects   
---|---  
usys.dis |  Global Procs and variables, keyboard translation tables, device translation tables, and panels from the library USYS.  Messages, help texts, language setups, menus, and menu bars from the library USYS for the language USA.   
usysicon.dis |  All glyphs from library USYS for language USA.   
usysLanguage.dis |  All objects from library USYS for language Language.   
usysappl.dis |  All objects not included in other files, that is, objects _not_ in libraries USYS and REL and _not_ for language USA.   
usysLibName.dis | Objects from LibName that are present in UOBJ.TEXT  
numgen.xml |  Counters from all libraries.   
  
The languages for which Uniface provides language-specific objects are:

  * arbArabic

  * dGerman

  * eEnglish

  * fFrench

  * hebHebrew

  * iItalian

  * jpnJapanese

  * nlDutch

  * sSwedish

Distribution files (*.dis) and the files containing dynamic object libraries (*.dol) are non-DBMS files in zip format. By default, Uniface expects to find these files in UnifaceInstallDir\uniface\usys. The assignments that are in effect when these files are created or referenced determine the actual location of the files. 

The following command line switch uses the distribution files usysappl.dis, usysnl.dis, usysf.dis, and usys.dis to build usys.dol. 

    /ins dol nl f

**Related Information**  

[/dis](dis.md "Create a set of application distribution files containing compiled application objects.")

[DOL Files](Dynamic_Object_Libraries.md "A Dynamic Object Library \(DOL\) contains compiled global objects needed by Uniface at run time. DOL files are used only for classic deployment, and can be generated using the /dol command switch.")

[Distribution Files](Distribution_files.md "Distribution files contain the objects needed to build a DOL file for the global objects used by Uniface \(classic deployment\). For standardized deployment, the global objects are provided as Uniface archive files \(UAR\) which can be used directly.")