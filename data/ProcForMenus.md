[📋 Table of Contents](../toc.md)

---

# Proc for Menus

You control how a menu item is displayed by using the Proc instructions in the Predisplay trigger:

Table 1. Proc Functions . 

![Note icon](../images/note_icon.gif)Note: These Proc functions are only available in the Predisplay trigger. 

Function  |  Description   
---|---  
[$check](check.md "Return or set the checked status of a menu item.") |  Setting $check to True places a checkmark before the menu item.  Setting $check to False removes the checkmark before the menu item.  If an icon has been defined for the menu item, the checkmark is placed over the icon. $check cannot be used in a menu bar.  
[$disable](disable.md "Return or set the selectable status of a menu item.") |  Setting $disable to True disables the menu item.  Setting $disable to False enables the menu item.  A disabled menu item is visible but cant be selected by the user. You can control how a disabled menu is presented in the menu properties  
[$hide](hide.md "Return or set the display status of a menu item.") |  Setting $hide to True hides the menu item.  Setting $hide to False shows the menu item.   
[$inlinemenu](inlinemenu.md "Insert or retrieve one or more menu items at the location of a dynamic menu placeholder") |  Menu items of type Dynamic menu are placeholders for menus that you define using Proc code. You assign the definition of your menu to $inlinemenu.  
  
Table 2. Proc Statements  Statement  |  Description   
---|---  
pulldown |  Use this statement to activate the menu when your Uniface application runs in character mode.   
pulldown/load |  Loads a new definition for the application menu bar.  

**Related Information**  

[Menu Properties](MenuProperties.md "Menu properties enable you to control the appearance of menus using the font, colors, and images. They are applicable only for Windows applications and are defined by the menu logical in the \[application\] section of the application initialization file \(usys.ini\).")

[Dynamic Menu Items](dynamicMenus.md "Dynamic menus contain one or more menu items that are generated at runtime, and inserted in a predetermined location of a drop-down or popup menu. They can be used, for example, to display and open recently accessed objects, list and switch between currently open windows, or provide a pop-up menu that is related to the value of a field.")