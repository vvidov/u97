[📋 Table of Contents](../toc.md)

---

# Dynamic Menu Items

Dynamic menus contain one or more menu items that are generated at runtime, and inserted in a predetermined location of a drop-down or popup menu. They can be used, for example, to display and open recently accessed objects, list and switch between currently open windows, or provide a pop-up menu that is related to the value of a field. 

The following illustration shows how menu items are inserted at the dynamic menu location.

![Graphical content.](../images/dynamic_menus.jpg)

Dynamic menus can contain menu options, separators, included menus, and cascaded menus. Included and cascaded menus in dynamic menus can reference static drop-down menu, but not popup menus. 

A cascaded menu can reference an existing drop-down menu or it can include another dynamic menu. This makes it possible to nest dynamic menus (although this should be implemented with caution, since it is possible to create menu loops). 

Dynamic menus do not have their own item text, nor can they have an accelerator or hint text. However, you can define these for the menu items inserted in the dynamic menu.

**Subtopics**

  * [Defining Dynamic Menus](definingDynamicMenus.md)  
You can dynamically control the content of a drop-down or pop-up menus using Proc code. First define a menu containing a menu item of type Dynamic Menu, then build the dynamic menu in the Predisplay trigger, and handle the use selection of an item in the Option trigger. 

**Related Information**  

[$inlinemenu](inlinemenu.md "Insert or retrieve one or more menu items at the location of a dynamic menu placeholder")

Predisplay

Option