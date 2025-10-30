[📋 Table of Contents](../toc.md)

---

# Menu Bar

Name of the menu bar initially displayed for the current form or application shell.

Expected Value: |  String of up to 32 characters. Supports Unicode.  
---|---  
Default Value: |  None  
  
## Description

Forms that do not have their own menu bar use the application menu bar. 

The values of the assignment settings $LANGUAGE and $VARIATION affect which menu bars are used at run time. 

## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.")
  * [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")

**Related Information**  

[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.")

[$LANGUAGE](LANGUAGE.md "Assign the language for global objects.")

$VARIATION