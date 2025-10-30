[📋 Table of Contents](../toc.md)

---

# /pan

Compile panels. 

/pan {/aft=DateTime} {/bef=DateTime} {Library} 

## Switches

/aft= or /bef=

## Parameters

Libraryname of the library containing the objects to compile; if omitted, all panels are compiled. Use wildcard characters to specify multiple libraries. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled panels is determined by the $RSO pathin resource files (\RSO\men\Menu@Library@Language.men), or in UOBJ.TEXT. 

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")