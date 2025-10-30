[📋 Table of Contents](../toc.md)

---

# /men

Compile menu bars, menus, and menu items. 

/men {/aft=DateTime} {/bef=DateTime} {Library} 

## Switches

/aft= or /bef=

## Parameters

Libraryname of the library containing the objects to compile; wildcard characters are permitted. If omitted, all menu bars, menus, and menu item are compiled. 

## Use With

idf.exeDevelopment Environment

## Description

The location of compiled menu bars, menus, and menu items is determined by the $RSO pathin resource files (\men\Menu@Library@Language.men), or in UOBJ.TEXT. 

**Related Information**  

[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.")