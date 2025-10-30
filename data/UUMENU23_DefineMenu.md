[📋 Table of Contents](../toc.md)

---

# Define Menu

Define menu bars and their associated menus.

## Fields

  * [Menu Path](menuPath.md "The structure of the current menu object, for example a menu bar and its associated dropdown menus.")

  * [Item](UMENUTITLE_Title.md "Text, of the menu item as displayed in the menu bar or menu, preceded by optional image.")

  * [Referenced Menu](UCASCADE_ReferencedMenu.md "Name of menu to display from this item")

  * Menu [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Type](menuItemType.md "Type of menu item.")

  * Item [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Accelerator](UACCELERATOR_Accelerator.md "Name to represent the keyboard shortcut for accessing this menu item")

  * [Enable Item by Default](UENABLE_EnableItemByDefault.md "Indicates whether to enable the item when the menu is first displayed")

  * [Hint Text](HELPTEXT_HintText.md "Text displayed in the message area at run time when the pointer is moved onto the menu object.")

## How to

  * [Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.")

  * [Defining Dynamic Menus](definingDynamicMenus.md "You can dynamically control the content of a drop-down or pop-up menus using Proc code. First define a menu containing a menu item of type Dynamic Menu, then build the dynamic menu in the Predisplay trigger, and handle the use selection of an item in the Option trigger.")

**Related Information**  

[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.")

[Menu Items](MENU_ITEMS.md "A menu item can be a menu option that results in an action, a reference to another menu, such as a cascaded menu or included menu, or a separator for grouping items. Menu items have associated triggers in which to program the conditions under which they are displayed and the action they perform.")