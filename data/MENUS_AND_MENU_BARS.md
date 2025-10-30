[📋 Table of Contents](../toc.md)

---

# Menu Objects

Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access. 

## Menu Bar

Menu barhorizontal menu beneath the title bar. A menu bar is the highest-level menu object and can be associated with a startup shell or a form. Each item in the menu bar references a drop-down menu. 

Figure 1. Menu Bar  
![menu bar](../images/menuBar.png)

## Drop-Down Menu

Drop-down menuvertical menu that contains menu options or references to other menus. It can be referenced by menu items in a menu bar or in another menu.

Figure 2. Drop-Down Menu  
![Drop-down menu](../images/menuDropdown.png)

## Pop-up Menu

Pop-up menuvertical menu that is displayed when the user right-clicks on the associated object (startup shell, form, entity, or field). It contains menu options or references to other menus.

Figure 3. Pop-up Menu  
![pop-up menu](../images/menuPopup.png)

## Menu Location

In Uniface, the menu bar is normally shown below the title bar of the application window. This is the default location for a menu bar specified in the startup shell. 

When a form that specifies a different menu bar is active, the startup shell's menu bar is replaced by the form's menu bar. However, if the form is displayed in a secondary window, the menu bar is shown below the title bar of the form.

Figure 4. Secondary Form with Menu  
![Secondary form has its own menu](../images/secondaryFormMenu.png)

## Features of Menu Objects

  * Multilingualyou can define sets of menus in different languages. To switch to a different language, set the $language variable to the desired language. 

  * Variationsyou create different variations of the same menu, for example, for different customers. To switch to a different variation, set $variation variable. 

  * Keyboard-enabledmenu items can selected by pressing the underlined character of the item text. By default, the key letter is automatically determined but you can override this in the menu item definition. You can also define a shortcut key in the menu item definition. For example, in a configuration file, you can map a logical definition such as FileOpen to the actual key combination `[Ctrl+O]`. This allows different users to use different shortcut keys. 

  * Hint textyou can define hint texts for menu items. These are shown in the message line of the application window when the user hovers over the item. 

  * Boolean item statusmenu items can be dynamically shown and hidden, enabled and disabled, checked and unchecked. 

  * Dynamic contentdrop-down and pop-up menus can have dynamic content. Using Proc code you can update these menus at run time. For example you can add menu items for recently accessed files or currently open windows. You can also create pop-up menus dynamically based on the current context. For example, you might need a field level pop-up menu where the content is related to the field value. 

  * Flexible appearancemenu properties enable you to control the appearance of menus using the font, colors, and images. The definitions are stored in a configuration file so the appearance can be altered without programming. This is only available for Windows applications.

  * Easy to maintainby defining one application menu bar as the default, and creating additional menu bars only for forms that need them, you limit the number of objects to maintain. 

In drop-down and pop-up menus, you can reuse other menus. They can be included in the main list of menu items or as a cascading menu that folds out. This limits the number of objects to maintain even further.

**Subtopics**

  * Menu Items  
A menu item can be a _menu option_ that results in an action, a _reference_ to another menu, such as a cascaded menu or included menu, or a separator for grouping items. Menu items have associated triggers in which to program the conditions under which they are displayed and the action they perform.
  * Menu Item Triggers  
Menu items have associated triggers in which to program the conditions under which they are displayed and the action they perform.
  * Proc for Menus  
You control how a menu item is displayed by using the Proc instructions in the Predisplay trigger:
  * [Menu Properties](MenuProperties.md)  
Menu properties enable you to control the appearance of menus using the font, colors, and images. They are applicable only for Windows applications and are defined by the menu logical in the [application] section of the application initialization file (usys.ini).
  * [Keyboard Shortcuts for Menu Items](Define_an_accelerator_key_for_a_menu.md)  
Menu definitions can define keyboard shortcuts that enable the user to select a menu item using the keyboard rather than the mouse. Keyboard shortcuts can be defined as an access key or an accelerator key.
  * [Defining and Using Menus](Define_a_menu.md)  
You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.
  * [Dynamic Menu Items](dynamicMenus.md)  
Dynamic menus contain one or more menu items that are generated at runtime, and inserted in a predetermined location of a drop-down or popup menu. They can be used, for example, to display and open recently accessed objects, list and switch between currently open windows, or provide a pop-up menu that is related to the value of a field. 

**Related Information**  

[Menus and Toolbars](MenusAndToolbars.md "Menus and toolbars are organized groups of items that enable users to see and execute application commands.")