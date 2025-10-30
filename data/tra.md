[📋 Table of Contents](../toc.md)

---

# /tra

Compile keyboard translation tables. 

/tra {/aft=DateTime} {/bef=DateTime} {/fil FileName} {Library} 

## Switches

  * /aft= or /bef=

  * /fil

## Parameters

Libraryname of the library containing the objects to compile; if omitted, all keyboard translation tables are compiled. You can use wildcard characters to specify a group of libraries. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled translation tables is determined by the $RSO pathIn resource files (\ktt\TranslationTableLibrary@.ktt ),or in UOBJ.TEXT. 

**Related Information**  

[Keyboard Translation Tables](Keyboard_translation_tables_IS.md "A keyboard translation table maps a sequence of input codes received from a keyboard or database to logical function codes and characters recognized by Uniface.")

[/key](key.md "Build keyboard translation tables in a character-based interface.")