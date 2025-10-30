[📋 Table of Contents](../toc.md)

---

# Menus and Toolbars

Menus and toolbars are organized groups of items that enable users to see and execute application commands. 

Menus usually provide access to a comprehensive list of application commands and functionality. Popup menus only contain commands that are applicable in a given context. Menus can contain both static and dynamic content, depending on how they are defined.

The format of menus can vary widely. For example:

  * Menu bara bar at the top of a window that contains drop-down menus.

  * Popup menua context-sensitive menu that is displayed when the user clicks a mouse button.

  * Ribbona rectangular area at the top of a window with tabs that present a subset of program functionality.

  * Accordiona stacked menu to the left or right of a window. Each item in the stack presents a subset of program functionality.

  * Sitemap or super-menua multi-column menu, often used in web applications.

Toolbars are usually floating panels of buttons that contain the most-frequently used commands or tools in a specific context. 

## Desktop Applications

In desktop, you can create menus and toolbars in several ways. You can: 

  * Use global objects to define traditional menus and toolbars. Uniface provides three types of menu object (menu bar, drop-down menu, and popup menu) for constructing menus, and a panel object for creating toolbars. For more information, see Menu Objects and Panels.

The menu items can have icons preceding menu options, and keyboard shortcuts for fast access. The appearance of these menus, including the font, colors, and selection highlighting can be controlled by setting properties in the application .ini file.

  * Use form container widgets, tab widgets, and pop-up forms to create rich and complex menu structures, such as ribbons, harmonicas, and site maps. For more information, see [Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form."), Popup Forms, and Tab.

## Web Applications

In web applications, menus can be implemented using the DropDownList widget (in dynamic server pages) or the Menu widget (in static server pages) to mimic menu behavior. For more information, see [DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.") and Menu.

**Related Information**  

[Defining Menus for Windows CE Applications](definingMenusForMobile.md "You can implement menus for mobile application just as you do for normal client/server applications.")

[DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.")

Menu