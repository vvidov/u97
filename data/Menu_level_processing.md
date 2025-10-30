[📋 Table of Contents](../toc.md)

---

# Menu-Level Processing 

Desktop and Windows CE applications can have menus defined by Uniface menu objects, and the processing done via menus can affect all levels of the application. 

Each item of a menu has an associated Option trigger. When a menu item is selected, the structure editor activates the associated Option trigger. For example, you can, have an option which stores all the data in the form, and an option which makes the currently active field blink. Menus allow application developers to build more user-friendliness into the applications they develop. 

If a macro statement in an Option trigger issues a structure editor function for which there is an associated trigger, this in turn activates the associated trigger. 

**Related Information**  

Option

[Menus and Toolbars](MenusAndToolbars.md "Menus and toolbars are organized groups of items that enable users to see and execute application commands.")