[📋 Table of Contents](../toc.md)

---

# /obj

Compile global objects. 

/obj {/aft=DateTime} {/bef=DateTime} {Library} 

## Switches

/aft= or /bef=

## Parameters

Libraryname of the library containing the objects to compile; if omitted, all global objects are compiled. You can use wildcard characters to specify a group of libraries. 

## Use With

idf.exeUniface Development Environment

## Description

The location of compiled global objects is determined by the $RSO path. 

Compile the keyboard translation tables, device translation tables, global variables, global Procs, global messages, help texts, glyphs, menu bars, menus, menu items, panels, and language setups from Library. 

The /obj switch is equivalent to using /dev, /gly, /lib, /men, /mes, /pan, and /tra.

**Related Information**  

[Global Objects](globalObjects.md "A global object is a reusable, technology-independent object that is centrally stored and available to all components running on a given host, regardless of the deployment environment.")

[Global Objects Storage](GLOBAL_OBJECTS_AND_UOBJ.md "All Uniface object definitions, including those for global objects, are stored in the Repository. When compiled, they are stored as resource files in the location specified by the $RESOURCES_OUTPUT assignment setting. This location is then also used for testing and debugging components.")