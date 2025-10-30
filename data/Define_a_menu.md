[📋 Table of Contents](../toc.md)

---

# Defining and Using Menus

You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.

## Before You Begin

You must define the library before defining menus. For more information, see Defining and Using Libraries.

![Tip icon](../images/tip_icon.jpg)Tip: To maximize reuse of menus, first define the drop-down menus, and then reference these in higher-level menus and menu bars.

Steps

  1. Choose Editors ► Library ► Menus and select the desired library. 

The Open Menu window displays a list of menu bars is displayed, if there are any.

However, if you have already defined menus during the session, the Define Menu dialog box is automatically opened at the last edited menu. To open or create another menu, choose File ► Open or File ► New.

  2. In the Open Menu window, enter the Name and a Language code, and click the icon for the type of menu you want to create. Then click OK.

     * ![Menu bar icon](../images/u7_menbar.gif) Menu Bar

     * ![Drop-Down Menu icon](../images/u7_mencas.gif) Drop-Down Menu

     * ![Popup Menu icon](../images/u7_menpop.gif) Popup Menu

You may be prompted to confirm the creation of a new menu before the Define Menu window opens. 

  3. Define the menu items. 

     1. Click New and enter the Item name.

![Tip icon](../images/tip_icon.jpg)Tip: When defining a menu bar, each item is a drop-down menu. If the drop-down menu has not yet been defined it is created on-the-fly. To edit the drop-down menu, choose File ► Open.

To right-align items in a drop-down menu, enter a vertical bar (|) in front of the text you want to right align. This functionality is specific to Windows platforms for both development and deployment. If you are deploying your application to a platform other than Windows, it is not advisable to use a vertical bar. 

     2. If you want to display an icon before the item text, use a GOLD ! (exclamation mark) to define a list string in the Item field:

{@Image | ^Glyph!} OptionText

For example: @..\images\file_open.png!Open file

![Important icon](../images/caution_icon.jpg)Important: 

Images are only displayed in menus if at least one menu property is set in the application .ini file. For example:
            
            ;usys.ini
            [application]
            menu=umenu(font=SansMedium)

For more information, see Item.

     3. Select the menu item Type and set the other properties in the Details section.

        * Referenced Menu

        * Accelerator

        * Enable Item by Default

        * Hint Text

  4. Click Triggers and edit the Option triggers of menu items to define the actions that are performed when the menu item is activated. 

You can also edit the Predisplay trigger to control the appearance of the menu before it is displayed. For more information, see Option and Predisplay.

  5. Choose File ► Compile to compile the menu.

  6. To test a menu bar, select it and choose File ► Test Menu.

You can only test a menu bar, not individual menus or items. 

  7. To test a pop-up menu: 

     1. Associate the menu with a field or entity on a form.

     2. Recompile and test the form.

  8. To associate a menu with a startup shell or form:

     1. Start the appropriate editor (choose Editors ► Startup shell or Form).

     2. Select a menu as the Menu Bar (Initial Menu Bar for startup shells) or as the Pop-up Menu.

**Related Information**  

Menu Items

Defining Menus for Windows CE Applications