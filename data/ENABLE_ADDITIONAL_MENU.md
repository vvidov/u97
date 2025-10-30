[📋 Table of Contents](../toc.md)

---

# Enable Additional Menu

Enable or disable the Additional menu option (on the Utilities menu). 

Use the Additional menu to make your own utilities available in your Development Environment. 

## How to

To add an item to the Additional menu option:

  1. Choose Editors ► Library ► Properties to define the USYS library.

  2. Create a customized menu with the name ADDITIONAL in the USYS library, or another library, and compile it. For more information, see [Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.").

![Note icon](../images/note_icon.gif)Note: You can define the ADDITIONAL menu in any library and language combination. If you do so, you must set $VARIATION and $LANGUAGE in the assignment file.

When you compile the new menu and its items and submenus, the libraries are compiled to the location specified by the $RESOURCES_OUTPUT assignment setting. If this is not set, they are compiled into the Repository. 

  3. Configure the Uniface Development Environment so that it can access the ADDITIONAL menu. Edit the idf.asn file:

     * If $RESOURCES_OUTPUT is set, add the location it specifies to the [RESOURCES] section. 

     * Otherwise, set $SEARCH_OBJECT to DBMS_FIRST, or update the DOL file. For more information, see Create or Update the DOL File.

  4. In the Development Environment, choose Utilities ► Preferences ► General and select Enable Additional Menu. 

  5. Choose Utilities ► Additional to see your new menu items. 

**Related Information**  

[Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.")

Standardized Deployment

Create or Update the DOL File

[$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.")

[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.")