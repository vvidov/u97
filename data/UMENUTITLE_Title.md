[📋 Table of Contents](../toc.md)

---

# Item

Text, of the menu item as displayed in the menu bar or menu, preceded by optional image. 

Attribute |  Value  
---|---  
Physical Property Name| UMENUTITLE  
Property Type| single-line string  
  
## Description

This property, rather than the Name of a referenced menu, determines the actual text of the menu option.

By default, the first character of the Item property serves as a mnemonic identifier for that item. To use a different character, a percent sign (%) must be included before the character, for example Fil%e to display File. 

To precede the Item text with an icon, you can specify an image or glyph and the text as a GOLD ! (exclamation mark) separated list:

{@Image | ^Glyph! } OptionText

For example: @file_open.png!Open file

Figure 1. Specifying an Image in Menu Option  
![Image and option text as Uniface list](../images/imagInMenu.png)

![Important icon](../images/caution_icon.jpg)Important: 

At runtime, icons are only displayed in menus only if at least one menu property is set in the application .ini file. For example:

     ;usys.ini
    [application]
    Menu = umenu(backcolor=control)

**Related Information**  

[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.")

[Menu Items](MENU_ITEMS.md "A menu item can be a menu option that results in an action, a reference to another menu, such as a cascaded menu or included menu, or a separator for grouping items. Menu items have associated triggers in which to program the conditions under which they are displayed and the action they perform.")

[Menu](menu_ini.md "Set the font, color, and image properties for menus.")