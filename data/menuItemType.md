[📋 Table of Contents](../toc.md)

---

# Type

Type of menu item. 

The available types of menu items depend on the type of menu. For example, a menu bar can only included separators and references to drop-down menus, whereas a drop-down menu can also include menu options and references to other menus. 

Table 1. Types of Menu Items Item type  |  Available In |  Triggers |  Description   
---|---|---|---  
Menu Option |  Drop-down Pop-up |  Predisplay Option |  Performs an action, such as activating a form or structure editor function.  
Dynamic Menu |  Drop-down Pop-up |  Predisplay Option |  Placeholder where additional menu items can be inserted at runtime by $inlinemenu Proc statements in the Predisplay trigger.  
Cascaded Menu |  Drop-down Pop-up |  Predisplay |  References a drop-down menu, displaying its contents as a separate menu cascading from the current menu. Use a cascading menu to include additional items in a menu that would otherwise cause the menu to be too long.  For usability, don't define more than three levels of cascading menus.  
Included Menu  |  Drop-down Pop-up |  None |  References a drop-down menu, copying its contents into the current menu during compilation. Use included menus to avoid duplicating menu item definitions.  
Separator  |  Drop-down Pop-up |  Predisplay |  Horizontal dividing line used to separate groups of related items.   
Drop-down Menu  |  Menu Bar |  Predisplay |  References a drop-down menu.   
Right Align Marker  |  Menu Bar |  Predisplay |  Causes subsequent items to be displayed on the right side of the application window.  Only one of these should or needs to be present in a menu bar.