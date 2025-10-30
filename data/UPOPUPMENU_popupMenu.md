[📋 Table of Contents](../toc.md)

---

# Pop-Up Menu

Context-sensitive menu that is displayed when the user clicks the Mouse button on the object associated with the menu. 

## Description

You can associate a pop-up menu with a startup shell, a form, an entity (all fields in that entity), or a field. The menu is displayed only when the user clicks on the associated object with the Mouse button. (Usually, this is the right mouse button.) 

The runtime context is determined by where the user clicks the Mouse button. The menu that is displayed is the first one found in the following order:

Table 1. Search Path for Pop-Up Menus Menu found  |  Description   
---|---  
Widget specific  |  The widget menu is displayed if a widget contains its own pop-up menu. For example, the Map widget or the OCX container widget.   
Field-level pop-up  |  If a pop-up menu is associated with a field on the form, this menu is displayed. You can define separate pop-up menus for each field on a form.   
Entity-level pop-up  |  If a pop-up menu is associated with an entity on a form, and no pop-up menus are defined for the fields, this menu is displayed. The entity-level pop-up menu is provided as a fallback if field-level pop-up menus are not defined.   
Form-level pop-up  |  If a pop-up menu is associated with a form, this menu is displayed for all objects on that form that do not have a pop-up menu defined.   
Startup shell level pop-up  |  If a pop-up menu is associated with a startup shell, this menu is displayed when no other pop-up menu is defined.   
Application panel  |  The application panel is displayed if no startup shell pop-up menu has not been defined.  Pop-up panels are provided for compatibility with earlier versions of Uniface.   
  
**Related Information**  

[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.")

[Menu Items](MENU_ITEMS.md "A menu item can be a menu option that results in an action, a reference to another menu, such as a cascaded menu or included menu, or a separator for grouping items. Menu items have associated triggers in which to program the conditions under which they are displayed and the action they perform.")

[Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.")